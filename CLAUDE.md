# AssetMonkey MCP (public repository)

The public face of AssetMonkey's MCP server for directories and people: setup guides and client manifests. The server itself lives in the backend (`asset-monkey-backend`, `src/interfaces/mcp/`); nothing here runs or is built. **This repository is public:** never put a key, a token, an internal name, a provider's name or anything from the private repositories here.

## What is here

- `README.md`: the wordmark (light and dark, a `<picture>`), four example models, setup in two steps (Claude Code first, every other client in a `<details>`), what to ask, what it makes. Keep it short: the full guides are the website's. The rule of the website and the API holds: **no model or company behind a generation is named** (Claude Code, Cursor and the other clients are the user's own and stay). No price or credit number is typed: plans and costs change, so the README links to the pricing page.
- `.cursor-plugin/plugin.json` and `mcp.json`: the plugin for Cursor's marketplace (Grok Build's plugin format: `mcp.json` at the root is found by itself; every `${VAR}` in it is declared under `variables`; paths are relative).
- `lhm.plugin.json`: LobeHub's marketplace manifest, published with `npx -y @lobehub/market-cli plugin publish https://github.com/asset-monkey/assetmonkey-mcp --dir .` (LobeHub reads `README.md` from `main` again at each `plugin update`). It has no field for a header: LobeHub learns the auth from its own crawler.
- `assets/logo.svg`: the logo the plugin manifest points to. `assets/logo-plate.png`: the logo on its paper plate, 1024 px square, for forms that ask for a logo with a background (Cursor's marketplace application).

## Keeping it true

Each manifest's `version` goes up when its text changes. The description is the same everywhere: the official MCP Registry's (`server.json` in the backend, at most 100 characters), the two manifests and the README's first line.

### Copied from other repositories

Nothing reads another repository; a copy changes when its original does, in the same task (workspace `CLAUDE.md`, "Copies").

| Copy | Original |
| --- | --- |
| `README.md`'s client snippets | `asset-monkey-frontend/src/pages/docs/clients.tsx` (each client's guide, checked against the client's documentation) |
| `README.md`'s list of what the server makes | the backend's MCP instructions (`src/interfaces/mcp/server.ts`) and `README.md`, "MCP" |
| `assets/showcase/*.webp` | `asset-monkey-frontend/public/examples/renders/` (ours, made with AssetMonkey) |
| the description in `.cursor-plugin/plugin.json`, `lhm.plugin.json` | `asset-monkey-backend/server.json` |
| `assets/logo.svg` | `asset-monkey-frontend/public/brand/mark.svg` |
| `assets/logo-plate.png` | `asset-monkey-frontend/design/brand/png/avatar-paper.png` |
| `assets/wordmark.svg`, `assets/wordmark-on-dark.svg` | `asset-monkey-frontend/design/brand/svg/logo.svg`, `logo-on-dark.svg` |
