# AssetMonkey MCP

[![AssetMonkey MCP connector](https://glama.ai/mcp/connectors/ai.assetmonkey/game-assets/badges/score.svg)](https://glama.ai/mcp/connectors/ai.assetmonkey/game-assets)

Let your coding agent make the assets your game needs, through one remote MCP server: 3D models, rigged and animated characters, pictures, game icons and UI pieces, sound effects, music, voice lines and seamless PBR materials.

- **Endpoint:** `https://assetmonkey.ai/mcp` (Streamable HTTP)
- **Auth:** `Authorization: Bearer am_...`, an API key from your AssetMonkey account
- **Official MCP Registry:** `ai.assetmonkey/game-assets`

This repository holds the setup guides and client manifests. The server is hosted by AssetMonkey; there is nothing to install or run.

## What your agent can make

- **3D models:** a game-ready GLB from words or a picture: one mesh, at most 20,000 triangles (or 10,000, 5,000 or 3,000), centred and 1 unit at its largest side.
- **Animated characters:** rigged on one of nine skeletons (human, fox, horse, bird, dragon, kaiju, spider, snake, shark) with skin weights, then animated from a library of clips. Animations cost no credits.
- **Your own GLB:** optimized as a game-ready prop, or rebuilt and rigged for animation.
- **Pictures, game icons and UI pieces:** icons cut out as PNGs, lists of them in one go, packed into an atlas; game screens split into their pieces.
- **Sounds:** sound effects, music tracks and voice lines (MP3).
- **Materials:** seamless PBR materials for floors, walls and ground.
- **Styles:** one look across pictures, icons, materials and the models made from them.

## Quick start

1. Make a free account and an API key at [assetmonkey.ai/studio/account/mcp](https://assetmonkey.ai/studio/account/mcp).
2. Add the server to your client (below).
3. Ask your agent: _"Use AssetMonkey to show my credits."_ It calls `get_account`, which is free. An `unauthorized` error means the key is wrong or was deleted.

The examples read the key from the environment variable `ASSETMONKEY_API_KEY`, or show `am_...` where you paste it. A file that holds your key itself is yours alone: do not commit it.

### Claude Code

```sh
claude mcp add --transport http --scope user assetmonkey \
  https://assetmonkey.ai/mcp \
  --header "Authorization: Bearer am_..."
```

Or for one project, in `.mcp.json`:

```json
{
  "mcpServers": {
    "assetmonkey": {
      "type": "http",
      "url": "https://assetmonkey.ai/mcp",
      "headers": { "Authorization": "Bearer ${ASSETMONKEY_API_KEY}" }
    }
  }
}
```

### Cursor

`~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "assetmonkey": {
      "url": "https://assetmonkey.ai/mcp",
      "headers": { "Authorization": "Bearer ${env:ASSETMONKEY_API_KEY}" }
    }
  }
}
```

### VS Code (GitHub Copilot)

`~/.copilot/mcp-config.json` (every workspace) or `.mcp.json` (one workspace):

```json
{
  "mcpServers": {
    "assetmonkey": {
      "type": "http",
      "url": "https://assetmonkey.ai/mcp",
      "headers": { "Authorization": "Bearer ${ASSETMONKEY_API_KEY}" },
      "tools": ["*"]
    }
  }
}
```

### Codex CLI

```sh
export ASSETMONKEY_API_KEY="am_..."
codex mcp add assetmonkey --url https://assetmonkey.ai/mcp \
  --bearer-token-env-var ASSETMONKEY_API_KEY
```

### Gemini CLI

```sh
gemini mcp add --transport http --scope user \
  --header "Authorization: Bearer am_..." \
  assetmonkey https://assetmonkey.ai/mcp
```

### Windsurf

`mcp_config.json` (Cascade's MCP menu, **Open MCP config file**):

```json
{
  "mcpServers": {
    "assetmonkey": {
      "serverUrl": "https://assetmonkey.ai/mcp",
      "headers": { "Authorization": "Bearer ${env:ASSETMONKEY_API_KEY}" }
    }
  }
}
```

### Cline

`cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "assetmonkey": {
      "type": "streamableHttp",
      "url": "https://assetmonkey.ai/mcp",
      "headers": { "Authorization": "Bearer am_..." },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

### Claude (Desktop, web and mobile)

**Customize > Connectors**, **+ Add**, **Add custom connector**: URL `https://assetmonkey.ai/mcp`, sign-in method **API key**, sent as **Authorization: Bearer**. Paste the key without `Bearer`.

Each client's full guide, with how to check it is connected: [assetmonkey.ai/docs/mcp](https://assetmonkey.ai/docs/mcp).

## Things to ask

- _"Make a rigged fox character for my Godot game and give it walk, run and idle animations."_
- _"Make 12 RPG item icons in one style and pack them into an atlas."_
- _"Make a stone floor material and a torch crackling sound for my dungeon."_
- _"Optimize this GLB for the web at 5,000 triangles."_

## How it works

Every generation is a job. A tool returns the job at once with its credits reserved; `get_job` with `wait_seconds` waits until it has finished, and `get_jobs` follows many at once. A retry with the same `idempotency_key` returns the same job, charged once, and a failed job gives its credits back. `estimate_cost` quotes an input before anything is spent; `get_account` shows the credits left. The server's instructions tell the agent which tool to use for what and what each error means.

## Plans

A free plan every month, and commercial use of what you make on every plan. Plans and what each asset costs: [assetmonkey.ai/pricing](https://assetmonkey.ai/pricing).

## More

- [MCP setup guides](https://assetmonkey.ai/docs/mcp) · [REST API reference](https://assetmonkey.ai/docs/api) · [llms.txt](https://assetmonkey.ai/llms.txt)
- [The studio](https://assetmonkey.ai/studio): the same tools in the browser
- Problems with the MCP server or these guides: [open an issue](../../issues). Anything else: [assetmonkey.ai/contact](https://assetmonkey.ai/contact).

## License

The files in this repository are under the [MIT License](LICENSE). The AssetMonkey service is under its [terms](https://assetmonkey.ai/terms).
