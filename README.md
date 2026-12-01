# KusArt MCP Server

Official remote **Model Context Protocol (MCP)** server for **[KusArt](https://kusart.com)** — generate anime illustrations, original characters (OCs), stickers, inpainted edits, upscaled prints, and anime image-to-video directly from **Claude**, **ChatGPT**, **Cursor**, **Codex**, and **VS Code**.

- **Remote Endpoint (Streamable HTTP)**: `https://api.kusa.pics/api/go/mcp`
- **Setup Guide & Live Model Catalog**: [https://kusart.com/mcp](https://kusart.com/mcp) ([日本語](https://kusart.com/ja/mcp))
- **SEP-2127 Server Card**: `https://kusart.com/.well-known/mcp.json` · `https://api.kusa.pics/.well-known/mcp.json`
- **OAuth 2.1 Discovery (PKCE + DCR)**: `https://api.kusa.pics/.well-known/oauth-protected-resource/api/go/mcp`

## Why KusArt MCP?

- **Zero local installation or GPU required**: Connect over remote Streamable HTTP in 30 seconds.
- **OAuth 2.1 or API Key**: Sign in with your regular KusArt account (configurable per-task & daily spending caps at [kusart.com/account/connected-apps](https://kusart.com/account/connected-apps)), or use `X-API-Key` for headless automation.
- **Quote before you spend**: Free `prepare_task` resolves defaults and quotes exact credits before `create_task` charges anything.
- **Interactive visual pickers**: Compatible hosts render clickable anime style galleries, LoRA pickers, video/dance templates, an inpaint brush canvas, and side-by-side model comparisons directly in chat.
- **18 annotated tools**: Complete MCP `readOnlyHint` / `destructiveHint` / `idempotentHint` / `openWorldHint` annotations across every tool.

## Quick Setup

### Claude (Web & Desktop)
1. Open **Settings → Connectors → Add custom connector**.
2. Paste `https://api.kusa.pics/api/go/mcp`.
3. Sign in with your KusArt account via OAuth 2.1 (no API key needed).

### Claude Code
```bash
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp
```

### Cursor / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "kusart": {
      "url": "https://api.kusa.pics/api/go/mcp"
    }
  }
}
```

### Codex
```bash
codex mcp add kusart --url https://api.kusa.pics/api/go/mcp
```

### API Key or stdio-only MCP Clients
```json
{
  "mcpServers": {
    "kusart": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://api.kusa.pics/api/go/mcp",
        "--header",
        "X-API-Key:${KUSART_API_KEY}"
      ]
    }
  }
}
```

## Available Tools (18)

| Group | Tools | Access |
| --- | --- | --- |
| **Discovery & Quoting** | `list_models`, `get_model`, `list_styles`, `prepare_task`, `get_balance` | Read-only · Free |
| **Visual Pickers & Prompts** | `pick_style`, `pick_lora`, `pick_template`, `pick_dance_template`, `pick_my_image` (OAuth), `pick_inpaint_area`, `enhance_prompt` | Free pickers (`enhance_prompt`: free OAuth / 1 credit API key) |
| **Generation & Media** | `create_task`, `compare_models`, `upload_image`, `upload_media` | Billable generations (quote first); free uploads up to 10 MB |
| **Task Control** | `get_task`, `cancel_task` | Poll results / cancel pending or running tasks |

## Related Links

- KusArt Web Studio: [https://kusart.com](https://kusart.com)
- KusArt API Portal: [https://kusart.com/api-for-business](https://kusart.com/api-for-business)
- KusArt Agent Skills (REST CLI scripts): [Kazama-Inc/kusart-skills](https://github.com/Kazama-Inc/kusart-skills)
- LLMs Index: [https://kusart.com/llms.txt](https://kusart.com/llms.txt)
- Terms & Privacy: [https://kusart.com/terms](https://kusart.com/terms) · [https://kusart.com/privacy](https://kusart.com/privacy)
- Support: `support@kusart.com`

## License

MIT
