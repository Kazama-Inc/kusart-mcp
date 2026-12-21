<div align="center">

# Kusart MCP Server

**Official Remote Model Context Protocol (MCP) Server for [Kusart](https://kusart.com)**

Generate anime illustrations, original characters (OCs), stickers, localized inpainting edits, 4× upscales, and AI anime videos directly inside **Claude**, **ChatGPT / Codex**, **Gemini**, **DeepSeek**, **Grok**, **Cursor**, **VS Code**, and **Windsurf**, with zero local GPU or model installation.

[![Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP-6366f1)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/MCP%20Tools-22%20Annotated-10b981)](#5-complete-tool-reference-22-tools)
[![Models](https://img.shields.io/badge/Live%20Models-17%20Image%20%26%20Video-f59e0b)](#1-core-capabilities--model-matrix)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%7C%20API%20Key-0ea5e9)](#2-authentication--how-to-get-an-api-key)
[![License](https://img.shields.io/badge/License-MIT-64748b)](LICENSE)

[![Install in Cursor](https://img.shields.io/badge/Cursor-Install%20MCP-000000?logo=cursor)](https://cursor.com/en/install-mcp?name=kusart&config=eyJ1cmwiOiJodHRwczovL2FwaS5rdXNhLnBpY3MvYXBpL2dvL21jcCJ9) [![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20MCP-0098FF?logo=visualstudiocode)](https://insiders.vscode.dev/redirect/mcp/install?name=kusart&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.kusa.pics%2Fapi%2Fgo%2Fmcp%22%7D) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.kusart%2Fanime-6366f1)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.kusart)

**English** · [简体中文](docs/README.zh-CN.md) · [繁體中文](docs/README.zh-TW.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md) · [Français](docs/README.fr.md) · [Español](docs/README.es.md) · [Português](docs/README.pt.md) · [Deutsch](docs/README.de.md)

</div>

---

> **Remote MCP Endpoint (Streamable HTTP):** `https://api.kusa.pics/api/go/mcp`
>
> Prefer interactive one-click setup tabs & live model pricing? Visit **[kusart.com/mcp](https://kusart.com/mcp)** ([日本語](https://kusart.com/ja/mcp)).

## Table of Contents

1. [Core Capabilities & Model Matrix](#1-core-capabilities--model-matrix)
2. [Authentication & How to Get an API Key](#2-authentication--how-to-get-an-api-key)
3. [Quick Connect by AI Model & Client](#3-quick-connect-by-ai-model--client)
4. [How to Use: Workflow & Prompt Examples](#4-how-to-use-workflow--prompt-examples)
5. [Complete Tool Reference (22 Tools)](#5-complete-tool-reference-22-tools)
6. [Discovery Endpoints & Ecosystem](#6-discovery-endpoints--ecosystem)
7. [Security, Spending Controls & FAQ](#7-security-spending-controls--faq)

---

## 1. Core Capabilities & Model Matrix

Kusart MCP is built for complete anime & illustration production workflows, not a bare text-to-image wrapper:

- **Anime & Illustration Generation (9 Models):** Hundreds of curated anime art styles (303 styles in `Kusa-Anima`, 159 styles in `Kusa-XL`), personal & community character/style LoRAs, high-aesthetic illustration (`Niji Journey v7`), weighted style blending (`Kusa-Easy`), painterly illustration (`Kusa-Krea2`), crisp poster/UI typography and refined scenes (`GPT Image`, including **GPT Image 2.6** `gpt-image-2.6-flare` / `gpt-image-2.6-sunburst`), and fast/flagship editing (`Nano Banana` / `Nano Banana Pro` / `Kusa-Mix`).
- **AI Video & Character Animation (4 Models):** Turn characters and illustrations into fluid anime video with audio (`Seedance 2.0`, `MiniMax H3`), drive characters with dance/motion templates at 720p/1080p (`Kusa-Dance`), or control first- and last-frame transitions (`Kusa-Unlimited`).
- **Character Editing, Stickers, Inpainting & 4× Upscale (4 Models):** Change an OC's outfit, pose, expression, or background while preserving identity (`OC Editor`), convert any character into 1–3 expression stickers (`Emoji Workshop`), repaint only brush-masked regions (`Inpaint`), or enlarge images up to 4× for print (`Upscale`).
- **Interactive Visual Pickers Inside Chat:** On MCP UI-capable hosts, Kusart renders clickable style galleries, LoRA pickers, video & dance template browsers, your personal Kusart gallery, a brush mask painter for inpainting, and side-by-side multi-model comparisons directly in chat. Text-only hosts automatically receive numbered preview sheets.
- **Cost-Safe Pre-Quoting:** Every paid workflow calls free `prepare_task` first to resolve defaults, recall your last-used OAuth settings, and quote exact credits before `create_task` charges anything.

### Live Model Catalog (17 Models)

Query `list_models` or visit [kusart.com/api-for-business/models](https://kusart.com/api-for-business/models) for live versions, parameter schemas, and real-time credit tiers.

| Category | Model | Slug | Highlights |
| --- | --- | --- | --- |
| **Image** | Kusa-Anima | `kusa-anima` | Anime illustration, 303 art styles, and custom/featured character LoRAs |
| **Image** | Kusa-XL | `kusa-xl` | Classic anime illustration, 159 art styles, and image-to-image |
| **Image** | Niji Journey v7 | `kusa-niji` | High-aesthetic anime illustrations, 4 images per run, style references |
| **Image** | Kusa-Mix | `kusa-mix` | All-purpose image generation & editing |
| **Image** | GPT Image | `kusa-canvas` | Includes **GPT Image 2.6** (`gpt-image-2.6-flare` / `gpt-image-2.6-sunburst`) for refined illustrations, crisp poster lettering, layouts, character cards, and UI artwork |
| **Image** | Kusa-Easy | `kusa-easy` | Weighted style blending, hand-painted aesthetic, natural-language prompts |
| **Image** | Kusa-Krea2 | `kusa-krea2` | Soft, painterly illustration from natural-language descriptions |
| **Image** | Nano Banana | `kusa-flash` | Fast image generation, editing, and character merch transformations |
| **Image** | Nano Banana Pro | `image-pro` | High-precision flagship image generation & complex editing |
| **Video** | Seedance 2.0 | `kusa-video` | Image, video, and audio reference-driven video generation with audio output |
| **Video** | MiniMax H3 | `kusa-motion` | Expressive character motion with synchronized audio |
| **Video** | Kusa-Dance | `kusa-dance` | Character dance & motion transfer (720p / 1080p; OAuth & API Key) |
| **Video** | Kusa-Unlimited | `kusa-unlimited` | Specialized image-to-video with first- and last-frame control |
| **Edit / Utility** | OC Editor | `oc-editor` | Edit outfit, pose, background, or expression while keeping character identity |
| **Edit / Utility** | Emoji Workshop | `emoji-workshop` | Generate expression stickers from a character image + 1–3 emojis |
| **Edit / Utility** | Inpaint | `inpaint` | Localized repainting using an interactive brush mask (`pick_inpaint_area`) |
| **Edit / Utility** | Upscale | `upscale` | Enlarge images up to 4× for print, wallpapers, and fine crops |

---

## 2. Authentication & How to Get an API Key

Kusart MCP supports two authentication modes. Choose whichever fits your client:

| Feature | Method A: OAuth 2.1 Sign-In (Recommended) | Method B: Kusart API Key (`X-API-Key`) |
| --- | --- | --- |
| **Setup** | Paste URL → sign in via browser (PKCE + DCR) | Send `X-API-Key: <YOUR_KUSART_API_KEY>` header |
| **Best For** | Claude, Cursor, Codex, Gemini CLI, personal creation | Grok API, DeepSeek clients, Gemini/Claude scripts, CI, team automation |
| **Pricing** | Your account / member pricing | Standard API list pricing (dedicated quota pool or account credits) |
| **Spending Controls** | Per-task & daily caps at [Connected Apps](https://kusart.com/account/connected-apps) | Manage, disable, or rotate keys at [API Keys](https://kusart.com/api-for-business/keys) |
| **Personal Library** | Unlocks `pick_my_image`, personal LoRAs, free `enhance_prompt`, plus all 17 models | All 17 models including `kusa-dance` & public LoRAs (`enhance_prompt`: 1 credit; `pick_my_image` & personal LoRAs require OAuth) |

### Step-by-Step: How to Get a Kusart API Key

1. **Sign in to Kusart:** Go to [https://kusart.com](https://kusart.com) and sign in (or create an account).
2. **Open the API Keys Console:** Navigate to **[https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys)** (or open **API Portal → API Keys**).
3. **Create a New Key:** Click **Create API Key**, enter a recognizable label (for example `mcp-gemini` or `mcp-deepseek`), and submit.
4. **Copy & Save Immediately:** Your full API key is displayed **once** upon creation for security. Copy it immediately and store it in an environment variable:
   ```bash
   export KUSART_API_KEY="your_api_key_here"
   ```
5. **Pass via `X-API-Key` Header:** Configure your MCP client or API call with header `X-API-Key: <YOUR_KUSART_API_KEY>` (not `Authorization: Bearer`). You can check remaining credits anytime via `get_balance` or revoke/rotate keys at [kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys).

> **Security tip:** Never hardcode your API key in public repositories or share screenshots containing it.

---

## 3. Quick Connect by AI Model & Client

Click any client panel below to expand its ready-to-paste configuration. *(GitHub Markdown does not execute JavaScript tabs; for interactive one-click tabs, use [kusart.com/mcp](https://kusart.com/mcp).)*

| AI Model / Client | Transport | Recommended Auth | Jump |
| --- | --- | --- | --- |
| **Claude** (Web, Desktop, Claude Code) | Native Streamable HTTP | OAuth 2.1 or `X-API-Key` | Expand below |
| **ChatGPT & Codex** | Native Streamable HTTP / Responses API | OAuth 2.1 or `X-API-Key` | Expand below |
| **Gemini** (Gemini CLI / Antigravity) | Native Streamable HTTP (`httpUrl`) | OAuth 2.1 or `X-API-Key` | Expand below |
| **DeepSeek** (Cherry Studio / Cline / Claude Code) | Streamable HTTP via MCP Client | `X-API-Key` | Expand below |
| **Grok (xAI)** (xAI Responses API / Clients) | Native Remote MCP (`type: "mcp"`) | `X-API-Key` | Expand below |
| **Cursor** | Native Streamable HTTP | OAuth 2.1 or `X-API-Key` | Expand below |
| **VS Code (Copilot) & Windsurf** | Native Streamable HTTP | OAuth 2.1 or `X-API-Key` | Expand below |
| **Any stdio-only MCP Client** | `mcp-remote` bridge | `X-API-Key` or OAuth | Expand below |

<details open>
<summary><strong>🟣 Claude: Claude Web, Claude Desktop & Claude Code</strong></summary>

#### Option 1: Claude Code CLI (One Command)
```bash
# OAuth 2.1 sign-in (recommended, no API key required)
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# Or with a Kusart API key
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```
Run `/mcp` inside Claude Code to verify connection or sign in.

#### Option 2: Claude Web & Claude Desktop
1. Open **Settings → Connectors → Add custom connector**.
2. Set the server URL to `https://api.kusa.pics/api/go/mcp`.
3. Authorize with your Kusart account via OAuth 2.1 and optionally set per-task / daily credit caps.

</details>

<details>
<summary><strong>🟢 ChatGPT & Codex</strong></summary>

#### Option 1: Codex CLI
```bash
codex mcp add kusart --url https://api.kusa.pics/api/go/mcp
```
Or add to `~/.codex/config.toml` (with API key header):
```toml
[mcp_servers.kusart]
url = "https://api.kusa.pics/api/go/mcp"
http_headers = { "X-API-Key" = "YOUR_KUSART_API_KEY" }
```

#### Option 2: ChatGPT Web (Connectors / Apps)
1. Open **Settings → Apps & Connectors → Create / Add MCP Server**.
2. Enter `https://api.kusa.pics/api/go/mcp` and sign in via OAuth 2.1.

#### Option 3: Responses API (Remote MCP Tool)
```json
{
  "model": "gpt-5",
  "input": "List Kusart anime models and quote a 1:1 illustration in Kusa-Anima.",
  "tools": [
    {
      "type": "mcp",
      "server_label": "kusart",
      "server_url": "https://api.kusa.pics/api/go/mcp",
      "headers": {
        "X-API-Key": "YOUR_KUSART_API_KEY"
      }
    }
  ]
}
```

</details>

<details>
<summary><strong>🔵 Gemini: Gemini CLI & Google MCP Clients</strong></summary>

#### Option 1: Gemini CLI (One Command)
```bash
# OAuth / default Streamable HTTP
gemini mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# Or with Kusart API key (saved globally via -s user)
gemini mcp add --transport http -s user kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```

#### Option 2: Manual `~/.gemini/settings.json` (or `.gemini/settings.json`)
> **Important:** Gemini CLI uses **`httpUrl`** (not `url`) for Streamable HTTP MCP servers.
```json
{
  "mcpServers": {
    "kusart": {
      "httpUrl": "https://api.kusa.pics/api/go/mcp",
      "headers": {
        "X-API-Key": "${KUSART_API_KEY}"
      }
    }
  }
}
```
Restart Gemini CLI and type `/mcp` to confirm `kusart` is connected.

</details>

<details>
<summary><strong>🐳 DeepSeek: Cherry Studio, Cline / Roo Code & Claude Code + DeepSeek API</strong></summary>

DeepSeek's web chat does not natively host remote MCP connectors yet, so connect DeepSeek models to Kusart MCP through any MCP-enabled client using your DeepSeek API key + Kusart API key:

#### Option 1: Cherry Studio / ChatWise / Open WebUI
1. Select your **DeepSeek** model (`deepseek-chat` or `deepseek-reasoner`) as the chat provider.
2. Go to **Settings → MCP Servers → Add Server**.
3. Choose **Type:** `Streamable HTTP`, **URL:** `https://api.kusa.pics/api/go/mcp`, and add header:
   ```text
   X-API-Key: YOUR_KUSART_API_KEY
   ```

#### Option 2: Cline / Roo Code (VS Code with DeepSeek Provider)
Add to your MCP settings JSON:
```json
{
  "mcpServers": {
    "kusart": {
      "type": "streamableHttp",
      "url": "https://api.kusa.pics/api/go/mcp",
      "headers": {
        "X-API-Key": "YOUR_KUSART_API_KEY"
      }
    }
  }
}
```

#### Option 3: Claude Code Powered by DeepSeek's Anthropic-Compatible Endpoint
```bash
export ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
export ANTHROPIC_AUTH_TOKEN="${DEEPSEEK_API_KEY}"
export ANTHROPIC_MODEL="deepseek-chat"

claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```

</details>

<details>
<summary><strong>⚫ Grok (xAI): xAI Responses API Remote MCP & MCP Clients</strong></summary>

#### Option 1: xAI API Native Remote MCP Tool
xAI's Responses API supports Remote MCP servers natively inside the `tools` array:
```json
{
  "model": "grok-4",
  "input": "Use Kusart MCP to list available anime art styles for kusa-anima.",
  "tools": [
    {
      "type": "mcp",
      "server_label": "kusart",
      "server_url": "https://api.kusa.pics/api/go/mcp",
      "headers": {
        "X-API-Key": "YOUR_KUSART_API_KEY"
      }
    }
  ]
}
```

#### Option 2: Grok inside Cursor, Cline, or Cherry Studio
Select Grok as your LLM provider in Cursor / Cline / Cherry Studio and configure the Streamable HTTP server:
```json
{
  "mcpServers": {
    "kusart": {
      "url": "https://api.kusa.pics/api/go/mcp",
      "headers": {
        "X-API-Key": "YOUR_KUSART_API_KEY"
      }
    }
  }
}
```

</details>

<details>
<summary><strong>⚡ Cursor</strong></summary>

Add to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "kusart": {
      "url": "https://api.kusa.pics/api/go/mcp"
    }
  }
}
```
On first tool call, Cursor opens your browser for OAuth 2.1 sign-in. To authenticate with an API key instead, add `"headers": { "X-API-Key": "YOUR_KUSART_API_KEY" }`.

</details>

<details>
<summary><strong>💻 VS Code (GitHub Copilot) & Windsurf</strong></summary>

#### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "kusart": {
      "type": "http",
      "url": "https://api.kusa.pics/api/go/mcp",
      "headers": {
        "X-API-Key": "${env:KUSART_API_KEY}"
      }
    }
  }
}
```
*(Omit `headers` if you prefer OAuth 2.1 browser sign-in.)*

#### Windsurf (`~/.codeium/windsurf/mcp_config.json`)
```json
{
  "mcpServers": {
    "kusart": {
      "serverUrl": "https://api.kusa.pics/api/go/mcp",
      "headers": {
        "X-API-Key": "YOUR_KUSART_API_KEY"
      }
    }
  }
}
```

</details>

<details>
<summary><strong>🔌 Generic / stdio-only MCP Clients (via <code>mcp-remote</code>)</strong></summary>

If your client only supports local `stdio` MCP servers, bridge cleanly with `mcp-remote` (requires Node.js 18+):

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
*(Remove `--header` and its value to trigger OAuth 2.1 browser login via `mcp-remote`.)*

</details>

---

## 4. How to Use: Workflow & Prompt Examples

Once connected, just talk to your AI assistant in natural language. Kusart MCP automatically chains discovery, visual picking, quoting, generation, and polling:

```text
User request
  └─▶ pick_style / pick_lora / pick_template   (Free · choose look visually)
        └─▶ prepare_task                       (Free · resolve params & exact credit quote)
              └─▶ User confirms quote
                    └─▶ create_task            (Charges quoted credits; image results return in ~25s)
                          └─▶ get_task         (Poll full-resolution image/video URLs + next steps)
```

### Copy & Paste to Try (3 Star Scenarios)

Paste any of these starter prompts into Claude, Cursor, or ChatGPT right after connecting:

1. **Anime Character Portrait (`kusa-anima`)**
   ```text
   Use Kusart (kusa-anima) to pick a soft watercolor anime style and generate a 2:3 vertical portrait of a silver-haired shrine maiden holding a glowing paper lantern in the rain. Quote credits first.
   ```
   - Calls: `pick_style` → `enhance_prompt` → `prepare_task` → `create_task` → `get_task`

2. **Refined Illustration & Crisp Typography (`gpt-image-2.6`)**
   ```text
   Use Kusart (kusa-canvas, gpt-image-2.6-sunburst) to illustrate a cozy sunset rooftop anime cafe scene with crisp Japanese signage and warm golden lighting. Quote credits first.
   ```
   - Calls: `prepare_task` → `create_task` → `get_task`

3. **Character Dance Animation (`kusa-dance`)**
   ```text
   Use Kusart (kusa-dance) to browse dance motion templates with pick_dance_template and animate my character image into a smooth 720p dance clip. Quote credits first.
   ```
   - Calls: `pick_dance_template` → `prepare_task` → `create_task` → `get_task`

### More Real Prompts You Can Try

1. **Compare Multiple Models Side by Side**
   > *"I'm not sure which model looks best for a cyberpunk catgirl café poster. Compare 3 suitable Kusart models side by side and show me the total price first."*
   - Calls: `compare_models` (quote first, then `confirm=true`)

2. **Edit Outfit, Make Stickers, Inpaint & 4× Upscale**
   > *"Take this character image URL, change her outfit into a winter coat with OC Editor, turn the result into 3 cute expression stickers with Emoji Workshop, and upscale the main illustration 4× for print."*
   - Calls: `prepare_task` (`oc-editor`) → `create_task` → `prepare_task` (`emoji-workshop`) → `prepare_task` (`upscale`)

3. **Check Remaining Balance & OAuth Spending Caps**
   > *"Check my Kusart credit balance and today's OAuth spending limit."*
   - Calls: `get_balance`

---

## 5. Complete Tool Reference (22 Tools)

All 22 tools declare complete MCP `annotations` (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) so MCP hosts distinguish safe read-only queries from billable or destructive actions.

### 5.1 Discovery, Quoting & Account Balance (Read-only · Free)

| Tool | Purpose | Auth |
| --- | --- | --- |
| `list_models` | List all active Kusart image & video models with slugs, summaries, and starting prices | OAuth / API Key |
| `get_model` | Fetch full parameter schema, version list, price tiers, caveats, and example payload for one model | OAuth / API Key |
| `list_styles` | Search and filter preset art styles for `kusa-anima`, `kusa-xl`, `kusa-easy`, or `kusa-niji` | OAuth / API Key |
| `prepare_task` | Free pre-flight check: recommends models, loads last-used OAuth settings, quotes exact credits, flags missing params | OAuth / API Key |
| `get_balance` | Query remaining credits plus OAuth daily limit, today's spend, and per-task cap | OAuth / API Key |

### 5.2 Visual Pickers & Prompt Assistance

| Tool | Purpose | Auth & Cost |
| --- | --- | --- |
| `pick_style` | Interactive style gallery (or numbered preview sheet) for style-capable models | OAuth / API Key · Free |
| `pick_lora` | Browse personal LoRAs (OAuth) and featured `kusa-anima` LoRAs with auto trigger words | OAuth / API Key · Free |
| `pick_template` | Pick tested prompt templates with covers for `kusa-video`, `kusa-motion`, `kusa-flash`, `image-pro` | OAuth / API Key · Free |
| `pick_dance_template` | Browse dance/motion video templates with video previews for `kusa-dance` | OAuth / API Key · Free |
| `pick_my_image` | Pick from your own recent Kusart creations for reference, editing, stickers, or upscaling | **OAuth only** · Free |
| `pick_inpaint_area` | Interactive brush canvas to paint the exact mask region for `inpaint` | OAuth / API Key · Free |
| `enhance_prompt` | Expand a short idea (any language) into rich Danbooru-style tags for `kusa-anima` / `kusa-xl` / `kusa-easy` | OAuth (Free) / API Key (1 credit) |

### 5.3 Generation, Comparison & Media Upload

| Tool | Purpose | Auth & Cost |
| --- | --- | --- |
| `create_task` | Submit an image, edit, sticker, upscale, or video generation task using confirmed parameters | OAuth / API Key · Billable |
| `compare_models` | Run 2–4 models side by side at their lowest tier on the same prompt (quotes before charging) | OAuth / API Key · Billable |
| `upload_image` | Upload a local image (JPG/PNG/WebP/GIF, base64, up to 10 MB) to obtain a public URL | OAuth / API Key · Free |
| `upload_media` | Upload local reference video (MP4/MOV) or audio (MP3/WAV/M4A/AAC/OGG/FLAC, up to 10 MB) | OAuth / API Key · Free |

### 5.4 Task Lifecycle Control

| Tool | Purpose | Annotations |
| --- | --- | --- |
| `get_task` | Poll progress, retrieve full-resolution image/video URLs, preview thumbnails, and suggested `next_steps` | Read-only · Free |
| `cancel_task` | Cancel a pending or running generation task | Destructive · Idempotent |

### 5.5 Watermark, Privacy & Copy Protection Settings

These settings belong to the Kusart account and are the same ones the Kusart website uses.

| Tool | Purpose | Auth & Cost |
| --- | --- | --- |
| `get_my_settings` | Show whether new results get the Kusart watermark, are public, or have copy protection enabled, and whether the account can change watermark/privacy (via membership or credit pack balance) | OAuth / API Key · Read-only · Free |
| `set_watermark` | Save whether new results get the watermark (members or accounts with a credit pack balance can turn it off) | OAuth / API Key · Free |
| `set_visibility` | Save whether new results are public or private (members or accounts with a credit pack balance can keep results private) | OAuth / API Key · Free |
| `set_copy_protection` | Save whether new results enable copy protection (available to all accounts, no membership or credit pack required; over an API key connection follows the request parameter only) | OAuth / API Key · Free |

---

## 6. Discovery Endpoints & Ecosystem

| Resource | URL |
| --- | --- |
| **MCP Streamable HTTP Endpoint** | `https://api.kusa.pics/api/go/mcp` |
| **Interactive Setup & Live Model Catalog** | [https://kusart.com/mcp](https://kusart.com/mcp) · [日本語](https://kusart.com/ja/mcp) |
| **SEP-2127 Server Card (Both Domains)** | `https://kusart.com/.well-known/mcp.json` · `https://api.kusa.pics/.well-known/mcp.json` |
| **OAuth 2.1 Protected Resource (RFC 9728)** | `https://api.kusa.pics/.well-known/oauth-protected-resource/api/go/mcp` |
| **OAuth 2.1 Authorization Server (RFC 8414)** | `https://api.kusa.pics/.well-known/oauth-authorization-server` |
| **LLMs Full Site & API Index** | [https://kusart.com/llms.txt](https://kusart.com/llms.txt) |
| **API Keys Console** | [https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys) |
| **OAuth Connected Apps & Limits** | [https://kusart.com/account/connected-apps](https://kusart.com/account/connected-apps) |
| **Kusart Agent Skills (REST CLI Pack)** | [Kazama-Inc/kusart-skills](https://github.com/Kazama-Inc/kusart-skills) |

---

## 7. Security, Spending Controls & FAQ

- **Will an AI assistant accidentally drain my credits?**
  No. `prepare_task` and `compare_models` (initial call) are designed to quote exact credits before execution. With OAuth 2.1, you can also set hard **per-task** and **daily** spending caps during authorization and revoke access anytime at [kusart.com/account/connected-apps](https://kusart.com/account/connected-apps).
- **What permissions does OAuth 2.1 request?**
  Three scoped permissions only: `tasks:create` (run/cancel tasks), `tasks:read` (poll results and browse your works), and `billing:read` (view balance and spending caps). It cannot change your password or manage other OAuth grants.
- **Why does `pick_my_image` ask me to sign in with OAuth?**
  `pick_my_image` and personal LoRAs access your personal Kusart asset library, which requires user-scoped OAuth 2.1 rather than a B2B API key. All 17 generation models (including `kusa-dance`) work with both OAuth 2.1 and API Key (`X-API-Key`).
- **What is the file upload limit?**
  `upload_image` and `upload_media` accept base64 payloads up to **10 MB**. For larger files, pass any public HTTPS image/video/audio URL directly in task parameters.
- **Need help or enterprise quota?**
  Visit [kusart.com/api-for-business](https://kusart.com/api-for-business) or contact `support@kusart.com`. Terms: [kusart.com/terms](https://kusart.com/terms) · Privacy: [kusart.com/privacy](https://kusart.com/privacy).
- **Do results have a watermark, and are they public?**
  By default, results made through MCP get the Kusart watermark, and with OAuth sign-in they are also public (they may appear in the Kusart community). Both follow your Kusart account settings, the same ones the website uses. Members and accounts with a credit pack balance can turn the watermark off or keep results private with `set_watermark` / `set_visibility` or on the account page at kusart.com. Copy protection (`set_copy_protection`) is available to all accounts without a membership or credit pack. Call `get_my_settings` to see what will apply; `create_task` results include `applied_settings`. Over an API key connection, `is_public` and `copy_protection` follow the request parameter only. Direct REST API calls (not through MCP) get no watermark unless they send `watermark: true`.

## License

[MIT](LICENSE)
