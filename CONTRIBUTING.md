# Contributing packages

## Requirements

- WASM component plugin (no native `.so` in community marketplace)
- Valid `plugin.toml` + `plugin.wasm`
- Optional but recommended: `wasm_hash` in both manifest and catalog
- Ed25519 signature per NAVI signing docs

## PR checklist

- [ ] Entry added/updated in `catalog.json`
- [ ] `artifact_dir` path exists and matches version
- [ ] `kind` set (`plugin` | `skill` | `mcp` | `integration`)
- [ ] `tags` help discovery (e.g. `discord`, `mcp`, `search`)
- [ ] Local install test: `navi plugin install-marketplace <id> --yes`

## Kind guidelines

| kind | Use when |
|------|----------|
| `plugin` | General tools |
| `skill` | Primarily injects skills / prompt packs |
| `mcp` | Wraps or launches MCP servers for the host |
| `integration` | External chat platforms / bots |

Do **not** hardcode servers, skills, or bots into the NAVI binary — ship them here.
