<p align="center">
  <a href="https://assetmonkey.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-on-dark.svg">
      <img src="assets/wordmark.svg" width="340" alt="AssetMonkey">
    </picture>
  </a>
</p>

<p align="center">
  <b>The MCP server for game assets.</b> Your AI agent makes them:<br>
  3D models, animated characters, icons, sounds, music and materials.
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/ai.assetmonkey/game-assets"><img src="https://glama.ai/mcp/connectors/ai.assetmonkey/game-assets/badges/score.svg" alt="AssetMonkey MCP connector on Glama"></a>
</p>

<p align="center">
  <img src="assets/showcase/explorer-v2.webp" height="150" alt="A rigged explorer character">
  <img src="assets/showcase/gorilla-v2.webp" height="150" alt="A rigged gorilla warrior">
  <img src="assets/showcase/jade-dragon.webp" height="150" alt="A jade dragon">
  <img src="assets/showcase/treasure-chest.webp" height="150" alt="A treasure chest">
  <br><sub>Made with AssetMonkey.</sub>
</p>

## Set up in 2 steps

**1. Get a free API key** at [assetmonkey.ai/studio/account/mcp](https://assetmonkey.ai/studio/account/mcp).

**2. Add AssetMonkey to your agent.** In Claude Code, run this with your key:

```sh
claude mcp add --transport http --scope user assetmonkey https://assetmonkey.ai/mcp \
  --header "Authorization: Bearer am_YOUR_KEY"
```

Then ask your agent: _"Use AssetMonkey to show my credits."_

Using another client? Open yours:

<details>
<summary><b>Cursor</b></summary>

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "assetmonkey": {
      "url": "https://assetmonkey.ai/mcp",
      "headers": { "Authorization": "Bearer am_YOUR_KEY" }
    }
  }
}
```

</details>

<details>
<summary><b>VS Code (GitHub Copilot)</b></summary>

Add to `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "assetmonkey": {
      "type": "http",
      "url": "https://assetmonkey.ai/mcp",
      "headers": { "Authorization": "Bearer am_YOUR_KEY" },
      "tools": ["*"]
    }
  }
}
```

</details>

<details>
<summary><b>Codex CLI</b></summary>

```sh
export ASSETMONKEY_API_KEY="am_YOUR_KEY"
codex mcp add assetmonkey --url https://assetmonkey.ai/mcp --bearer-token-env-var ASSETMONKEY_API_KEY
```

</details>

<details>
<summary><b>Gemini CLI</b></summary>

```sh
gemini mcp add --transport http --scope user --header "Authorization: Bearer am_YOUR_KEY" \
  assetmonkey https://assetmonkey.ai/mcp
```

</details>

<details>
<summary><b>Windsurf</b></summary>

Add to `mcp_config.json` (Cascade's MCP menu, **Open MCP config file**):

```json
{
  "mcpServers": {
    "assetmonkey": {
      "serverUrl": "https://assetmonkey.ai/mcp",
      "headers": { "Authorization": "Bearer am_YOUR_KEY" }
    }
  }
}
```

</details>

<details>
<summary><b>Cline</b></summary>

Add to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "assetmonkey": {
      "type": "streamableHttp",
      "url": "https://assetmonkey.ai/mcp",
      "headers": { "Authorization": "Bearer am_YOUR_KEY" }
    }
  }
}
```

</details>

<details>
<summary><b>Claude (desktop, web, mobile)</b></summary>

**Customize > Connectors**, **+ Add**, **Add custom connector**:

- URL: `https://assetmonkey.ai/mcp`
- Sign-in method: **API key**, sent as **Authorization: Bearer**
- Key: `am_YOUR_KEY` (without `Bearer`)

</details>

<details>
<summary><b>Any other client</b></summary>

- URL: `https://assetmonkey.ai/mcp` (Streamable HTTP)
- Header: `Authorization: Bearer am_YOUR_KEY`

</details>

A file with your key in it is yours alone: keep it out of git. Each client's full guide: [assetmonkey.ai/docs/mcp](https://assetmonkey.ai/docs/mcp).

## Things to ask

- _"Make a rigged fox character for my Godot game and give it walk, run and idle animations."_
- _"Make 12 RPG item icons in one style and pack them into an atlas."_
- _"Make a stone floor material and a torch crackling sound for my dungeon."_
- _"Optimize this GLB for the web at 5,000 triangles."_

## What it makes

| Asset | What you get |
| --- | --- |
| 🧊 **3D models** | Game-ready GLB, one mesh, the fewest triangles that look right (or any count from 2,000 to 100,000) |
| 🦍 **Animated characters** | Rigged on one of nine skeletons, their triangles measured standing and bent; animated from a clip library; animations are free |
| 🖼️ **Pictures, icons and UI** | Icons cut out as PNG, packed into atlases; game screens split into pieces |
| 🔊 **Sounds** | Sound effects, music and voice lines |
| 🧱 **Materials** | Seamless PBR materials for floors, walls and ground |
| 🛠️ **Your own GLB** | Optimized as a prop, rebuilt and rigged, or, rigged, made lighter with its skeleton kept |

A free plan every month, and commercial use of what you make on every plan: [pricing](https://assetmonkey.ai/pricing).

## More

[Docs](https://assetmonkey.ai/docs/mcp) · [REST API](https://assetmonkey.ai/docs/api) · [Studio](https://assetmonkey.ai/studio) · [llms.txt](https://assetmonkey.ai/llms.txt) · [Contact](https://assetmonkey.ai/contact)

Something wrong with the server or these guides? [Open an issue](../../issues).

The files here are under the [MIT License](LICENSE); the service is under its [terms](https://assetmonkey.ai/terms).
