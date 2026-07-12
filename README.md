# navi-marketplace

Official **plugin marketplace** for [NAVI](https://github.com/navi-ai-org/navi).

NAVI installs **everything** from this registry as a **plugin package** (WASM + `plugin.toml`):

| Kind (catalog `kind`) | What it provides | Examples |
|----------------------|------------------|----------|
| `tool` / `plugin` | Tools & capabilities | Browser helpers, utilities |
| `skill` | Skill packs (prompt instructions + tool policy) | Project workflows, SOPs |
| `mcp` | MCP server adapters (stdio/SSE launched via plugin host) | Search, browser, docs |
| `integration` | Messaging / channel bots | Discord, Telegram, Signal, Slack |

Default catalog URL (built into NAVI):

```text
https://raw.githubusercontent.com/navi-ai-org/navi-marketplace/main/catalog.json
```

Override in `~/.config/navi/config.toml`:

```toml
[plugin_marketplace]
registry_url = "https://raw.githubusercontent.com/navi-ai-org/navi-marketplace/main/catalog.json"
```

## Layout

```text
catalog.json
artifacts/<plugin-id>/<version>/
  plugin.toml      # manifest (required)
  plugin.wasm      # WASM component entry (required)
  README.md         # optional
  assets/           # optional
```

## Catalog entry

```json
{
  "id": "discord-bot",
  "name": "Discord Bot",
  "description": "Connect NAVI to a Discord server",
  "version": "0.1.0",
  "publisher": "gh:navi-ai-org",
  "kind": "integration",
  "tags": ["discord", "bot", "messaging"],
  "artifact_dir": "artifacts/discord-bot/0.1.0",
  "wasm_hash": "sha256:..."
}
```

- `kind` and `tags` are optional for older clients (default kind = `plugin`).
- `artifact_dir` is relative to this repo root / catalog URL.
- `wasm_hash` must match the packaged `.wasm` when set.

## Install (users)

```bash
navi plugin search discord
navi plugin install-marketplace discord-bot --yes
navi plugin list
```

TUI: **Commands → Extensions → Plugins** (marketplace search/install).

## Publish (maintainers)

1. Build a WASM component plugin that implements the NAVI plugin WIT.
2. Write `plugin.toml` with trust level `Community`, hashes, and signature (see NAVI ADRs 0008–0010).
3. Place artifacts under `artifacts/<id>/<version>/`.
4. Add/update the entry in `catalog.json`.
5. Open a PR to this repo; CI validates catalog + hashes.

## Roadmap packages (not yet published)

These will land as installable plugins here (not hardcoded in the NAVI binary):

**MCP adapters**
- `mcp-web-search`, `mcp-browser`, `mcp-fetch`, …

**Skills**
- skill packs for common workflows (publish as `kind: skill`)

**Messaging integrations**
- `discord-bot`, `telegram-bot`, `signal-bot`, `slack-bot`

## Security

Install path enforces catalog hash (optional), manifest WASM hash, Ed25519 signature, and community trust validation. See NAVI docs:

- ADR 0008 plugin signing  
- ADR 0009 marketplace distribution  
- ADR 0010 lockfile approval  

## License

Apache-2.0 (same as NAVI), unless a package states otherwise.
