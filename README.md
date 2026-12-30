<div align="center">

# Kusart MCP Server

**Official Remote Model Context Protocol (MCP) Server for [Kusart](https://kusart.com)**

Generate anime illustrations, consistent original characters (OCs), reaction stickers, localized inpainting edits, 4× upscales, and AI anime videos directly inside **Claude**, **ChatGPT / Codex**, **Gemini**, **DeepSeek**, **Grok**, **Cursor**, **VS Code**, **Windsurf**, **Cline**, and **OpenClaw** — zero local GPU or model installation required.

[![Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20SSE-6366f1)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/MCP%20Tools-23%20Annotated-10b981)](#5-complete-tool-reference-23-tools)
[![Prompts](https://img.shields.io/badge/MCP%20Prompts-5%20Built--in-8b5cf6)](#4-built-in-slash-prompts--workflow-examples)
[![Models](https://img.shields.io/badge/Live%20Models-17%20Image%20%26%20Video-f59e0b)](#1-core-capabilities--model-matrix)
[![Free Credits](https://img.shields.io/badge/Free%20Credits-200%20Welcome%20%2B%20100%2Fday-ec4899)](#2-authentication--how-to-get-an-api-key)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%7C%20API%20Key-0ea5e9)](#2-authentication--how-to-get-an-api-key)
[![License](https://img.shields.io/badge/License-MIT-64748b)](LICENSE)

[![Install in Cursor](https://img.shields.io/badge/Cursor-Install%20MCP-000000?logo=cursor)](https://cursor.com/en/install-mcp?name=kusart&config=eyJ1cmwiOiJodHRwczovL2FwaS5rdXNhLnBpY3MvYXBpL2dvL21jcCJ9) [![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20MCP-0098FF?logo=visualstudiocode)](https://insiders.vscode.dev/redirect/mcp/install?name=kusart&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.kusa.pics%2Fapi%2Fgo%2Fmcp%22%7D) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.kusart%2Fanime-6366f1)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.kusart) [![Glama](https://img.shields.io/badge/Glama-Listed-14b8a6)](https://glama.ai/mcp/servers/kazama-inc/kusart-mcp-server)

**English** · [简体中文](docs/README.zh-CN.md) · [繁體中文](docs/README.zh-TW.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md) · [Français](docs/README.fr.md) · [Español](docs/README.es.md) · [Português](docs/README.pt.md) · [Deutsch](docs/README.de.md)

</div>

---

> **Remote MCP Endpoint (Streamable HTTP + SSE):** `https://api.kusa.pics/api/go/mcp`
>
> **Start Free:** Sign in via OAuth 2.1 to automatically receive **200 free welcome credits** on first login + **100 free daily credits** (anime images start at 8–10 credits — no credit card required).
>
> **Interactive Setup (8 Languages):** **[kusart.com/mcp](https://kusart.com/mcp)** · [日本語](https://kusart.com/ja/mcp) · [繁體中文](https://kusart.com/zh-TW/mcp) · [한국어](https://kusart.com/ko/mcp) · [Français](https://kusart.com/fr/mcp) · [Español](https://kusart.com/es/mcp) · [Português](https://kusart.com/pt/mcp) · [Deutsch](https://kusart.com/de/mcp)

## Table of Contents

1. [Core Capabilities & Model Matrix](#1-core-capabilities--model-matrix)
2. [Authentication & How to Get an API Key](#2-authentication--how-to-get-an-api-key)
3. [Quick Connect by AI Model & Client](#3-quick-connect-by-ai-model--client)
4. [Built-in Slash Prompts & Workflow Examples](#4-built-in-slash-prompts--workflow-examples)
5. [Complete Tool Reference (23 Tools)](#5-complete-tool-reference-23-tools)
6. [Discovery Endpoints & Ecosystem](#6-discovery-endpoints--ecosystem)
7. [Security, Spending Controls & FAQ](#7-security-spending-controls--faq)

---

## 1. Core Capabilities & Model Matrix

Kusart MCP is built for end-to-end anime & illustration production workflows inside AI coding and chat agents — not a bare text-to-image wrapper:

- **Anime & Illustration Generation (9 Models):** Hundreds of curated anime art styles (303 styles in `Kusa-Anima`, 159 styles in `Kusa-XL`), personal & community character/style LoRAs, high-aesthetic illustration (`Niji Journey v7`), weighted style blending (`Kusa-Easy`), painterly illustration (`Kusa-Krea2`), crisp poster/UI typography and refined scenes (`GPT Image`, including **GPT Image 2.6**), and fast/flagship editing (`Nano Banana` / `Nano Banana Pro` / `Kusa-Mix`).
- **AI Video & Character Animation (4 Models):** Turn characters and illustrations into fluid anime video with synchronized audio (`Seedance 2.0`, `MiniMax H3`), drive characters with dance/motion templates at 720p/1080p (`Kusa-Dance`), or control first- and last-frame transitions (`Kusa-Unlimited`).
- **Character Editing, Stickers, Inpainting & 4× Upscale (4 Models):** Change an OC's outfit, pose, expression, or background while preserving identity (`OC Editor`), convert any character into expression stickers (`Emoji Workshop`), repaint only brush-masked regions (`Inpaint`), or enlarge images up to 4× for print (`Upscale`).
- **Saved Character / OC Library (`list_my_characters`):** Pull your saved Kusart characters with their appearance tags and reference image URLs straight into turnarounds, outfit swaps, stickers, posters, or videos.
- **5 Built-in Slash Prompts (`prompts/list`):** Ready-to-run workflow templates (`anime_character_sheet`, `chibi_sticker_pack`, `outfit_swap`, `illust_to_video`, `character_poster`) surfaced directly in Claude, Cursor, Codex, and MCP-compliant clients.
- **Streamable HTTP SSE Live Progress (`notifications/progress`):** Clients sending `Accept: text/event-stream` and `_meta.progressToken` receive real-time monotonic progress frames during `create_task`, `get_task(wait_seconds)`, and `compare_models` (up to 60s server-side wait with SSE, 45s JSON), preventing client timeouts on slow renders and videos.
- **Direct HTTP File Upload (`create_upload_link` + `check_upload`):** Generate 15-minute single-use multipart upload URLs for local images (≤10 MB), audio (≤20 MB), and video (≤50 MB) — completely bypassing base64 token bloat in agent context windows.
- **Interactive Visual Pickers & Cost-Safe Pre-Quoting:** Clickable style galleries, LoRA pickers, video/dance template browsers, personal gallery picker, brush mask painter, and free `prepare_task` pre-quoting before any credit is charged.

### Live Model Catalog (17 Models)

Query `list_models` or visit [kusart.com/api-for-business/models](https://kusart.com/api-for-business/models) for live versions, parameter schemas, and real-time credit tiers.

| Category | Model | Slug | Starting Price | Highlights |
| --- | --- | --- | --- | --- |
| **Image** | Kusa-Anima | `kusa-anima` | 10 cr / img | Anime illustration, 303 art styles, and custom/featured character LoRAs |
| **Image** | Kusa-XL | `kusa-xl` | 10 cr / img | Classic anime illustration, 159 art styles, and image-to-image |
| **Image** | GPT Image | `gpt-image` | 8 cr / img | Includes **GPT Image 2.6** for refined illustrations, crisp poster lettering, layouts, character cards & UI |
| **Image** | Kusa-Krea2 | `kusa-krea2` | 15 cr / img | Soft, painterly illustration from natural-language descriptions |
| **Image** | Kusa-Easy | `kusa-easy` | 20 cr / img | Weighted style blending, hand-painted aesthetic, natural-language prompts |
| **Image** | Nano Banana | `kusa-flash` | 40 cr / img | Fast image generation, editing, and character merch transformations |
| **Image** | Kusa-Mix | `kusa-mix` | 45 cr / img | All-purpose multi-reference image generation & editing |
| **Image** | Niji Journey v7 | `kusa-niji` | 100 cr / req | High-aesthetic anime illustrations, 4 images per run, style references |
| **Image** | Nano Banana Pro | `image-pro` | 160 cr / img | High-precision flagship image generation & complex editing |
| **Video** | Kusa-Unlimited | `kusa-unlimited` | 10 cr / sec | Specialized image-to-video with first- and last-frame control |
| **Video** | Kusa-Dance | `kusa-dance` | 20 cr / sec | Character dance & motion transfer (720p / 1080p; OAuth & API Key) |
| **Video** | Seedance 2.0 | `kusa-video` | 30 cr / sec | Image, video, and audio reference-driven video generation with audio output |
| **Video** | MiniMax H3 | `kusa-motion` | 50 cr / sec | Expressive character motion with synchronized audio |
| **Edit / Utility** | Emoji Workshop | `emoji-workshop` | 9 cr / img | Generate expression stickers from a character image + 1–3 emojis |
| **Edit / Utility** | Inpaint | `inpaint` | 10 cr / img | Localized repainting using an interactive brush mask (`pick_inpaint_area`) |
| **Edit / Utility** | OC Editor | `oc-editor` | 40 cr / img | Edit outfit, pose, background, or expression while keeping character identity |
| **Edit / Utility** | Upscale | `upscale` | 40 cr / img | Enlarge images up to 4× for print, wallpapers, and fine crops |

---

## 2. Authentication & How to Get an API Key

Kusart MCP supports two authentication modes. Choose whichever fits your client:

| Feature | Method A: OAuth 2.1 Sign-In (Recommended) | Method B: Kusart API Key (`X-API-Key`) |
| --- | --- | --- |
| **Setup** | Paste URL or click 1-click badge → sign in via browser (PKCE + DCR) | Send `X-API-Key: <YOUR_KUSART_API_KEY>` header |
| **Free Credits** | **200 free welcome credits** auto-granted on first OAuth sign-in + **100 daily credits** | Account credits or dedicated B2B quota pool |
| **Best For** | Claude, Cursor, VS Code, ChatGPT/Codex, Windsurf, Gemini CLI, personal creation | Grok API, DeepSeek clients, Cline/OpenClaw scripts, CI, team automation |
| **Pricing** | Your Kusart account / member pricing | Standard API list pricing |
| **Spending Controls** | Per-task & daily caps at [Connected Apps](https://kusart.com/account/connected-apps) | Manage, disable, or rotate keys at [API Keys](https://kusart.com/api-for-business/keys) |
| **Personal Library** | Unlocks `list_my_characters`, `pick_my_image`, personal LoRAs, free `enhance_prompt`, plus all 17 models | All 17 models including `kusa-dance` & public LoRAs (`enhance_prompt`: 1 credit; `list_my_characters`, `pick_my_image` & personal LoRAs require OAuth) |

### Step-by-Step: How to Get a Kusart API Key

1. **Sign in to Kusart:** Go to [https://kusart.com](https://kusart.com) and sign in (or create an account).
2. **Open the API Keys Console:** Navigate to **[https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys)** (or open **API Portal → API Keys**).
3. **Create a New Key:** Click **Create API Key**, enter a recognizable label (for example `mcp-cursor` or `mcp-cline`), and submit.
4. **Copy & Save Immediately:** Your full API key is displayed **once** upon creation for security. Copy it immediately and store it in an environment variable:
   ```bash
   export KUSART_API_KEY="your_api_key_here"
   ```
5. **Pass via `X-API-Key` Header:** Configure your MCP client or API call with header `X-API-Key: <YOUR_KUSART_API_KEY>` (not `Authorization: Bearer`). Check remaining credits anytime via `get_balance` or revoke/rotate keys at [kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys).

> **Security tip:** Never hardcode your API key in public repositories or share screenshots containing it.

---

## 3. Quick Connect by AI Model & Client

Click any client panel below to expand its ready-to-paste configuration. *(For interactive one-click setup tabs in 8 languages, visit [kusart.com/mcp](https://kusart.com/mcp).)*

| AI Model / Client | Transport | Recommended Auth | Quick Action |
| --- | --- | --- | --- |
| **Cursor** | Native Streamable HTTP + SSE | OAuth 2.1 or `X-API-Key` | [Install in Cursor](https://cursor.com/en/install-mcp?name=kusart&config=eyJ1cmwiOiJodHRwczovL2FwaS5rdXNhLnBpY3MvYXBpL2dvL21jcCJ9) |
| **VS Code (Copilot)** | Native Streamable HTTP + SSE | OAuth 2.1 or `X-API-Key` | [Install in VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=kusart&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.kusa.pics%2Fapi%2Fgo%2Fmcp%22%7D) |
| **Claude** (Web, Desktop, Claude Code) | Native Streamable HTTP + SSE | OAuth 2.1 or `X-API-Key` | Expand below |
| **ChatGPT & Codex** | Native Streamable HTTP / Responses API | OAuth 2.1 or `X-API-Key` | Expand below |
| **Windsurf** | Native Streamable HTTP | OAuth 2.1 or `X-API-Key` | Expand below |
| **Cline / Roo Code / OpenClaw** | Streamable HTTP (`streamableHttp`) | `X-API-Key` or OAuth 2.1 | Expand below |
| **Gemini** (Gemini CLI / Antigravity) | Native Streamable HTTP (`httpUrl`) | OAuth 2.1 or `X-API-Key` | Expand below |
| **DeepSeek** (Cherry Studio / Cline / Claude Code) | Streamable HTTP via MCP Client | `X-API-Key` | Expand below |
| **Grok (xAI)** (xAI Responses API / Clients) | Native Remote MCP (`type: "mcp"`) | `X-API-Key` | Expand below |
| **Any stdio-only MCP Client** | `mcp-remote` bridge | `X-API-Key` or OAuth 2.1 | Expand below |

<details open>
<summary><strong>🟣 Claude: Claude Web, Claude Desktop & Claude Code</strong></summary>

#### Option 1: Claude Code CLI (One Command)
```bash
# OAuth 2.1 sign-in (recommended, auto-grants 200 free welcome credits)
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
<summary><strong>⚡ Cursor (1-Click Install or <code>mcp.json</code>)</strong></summary>

Click **[Install in Cursor](https://cursor.com/en/install-mcp?name=kusart&config=eyJ1cmwiOiJodHRwczovL2FwaS5rdXNhLnBpY3MvYXBpL2dvL21jcCJ9)** or add to `~/.cursor/mcp.json` (global) / `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "kusart": {
      "url": "https://api.kusa.pics/api/go/mcp"
    }
  }
}
```
On first tool call, Cursor opens your browser for OAuth 2.1 sign-in (200 welcome credits auto-granted). To authenticate with an API key instead, add `"headers": { "X-API-Key": "YOUR_KUSART_API_KEY" }`.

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
<summary><strong>💻 VS Code (GitHub Copilot) & Windsurf</strong></summary>

#### VS Code (1-Click or `.vscode/mcp.json`)
Click **[Install in VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=kusart&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.kusa.pics%2Fapi%2Fgo%2Fmcp%22%7D)** or add to `.vscode/mcp.json`:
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
      "serverUrl": "https://api.kusa.pics/api/go/mcp"
    }
  }
}
```
*(Add `"headers": { "X-API-Key": "YOUR_KUSART_API_KEY" }` if using an API key instead of OAuth 2.1.)*

</details>

<details>
<summary><strong>🛠️ Cline, Roo Code & OpenClaw</strong></summary>

Add to your MCP settings JSON (Cline `cline_mcp_settings.json`, Roo Code, or OpenClaw MCP config):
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

Connect DeepSeek models to Kusart MCP through any MCP-enabled client using your DeepSeek API key + Kusart API key:

#### Option 1: Cherry Studio / ChatWise / Open WebUI
1. Select your **DeepSeek** model (`deepseek-chat` or `deepseek-reasoner`) as the chat provider.
2. Go to **Settings → MCP Servers → Add Server**.
3. Choose **Type:** `Streamable HTTP`, **URL:** `https://api.kusa.pics/api/go/mcp`, and add header:
   ```text
   X-API-Key: YOUR_KUSART_API_KEY
   ```

#### Option 2: Claude Code Powered by DeepSeek's Anthropic-Compatible Endpoint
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
Select Grok as your LLM provider and configure the Streamable HTTP server:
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

## 4. Built-in Slash Prompts & Workflow Examples

### 5 Built-in MCP Prompts (`prompts/list`)

MCP clients that support slash commands (Claude, Cursor, Codex, etc.) expose 5 ready-made Kusart creative workflows directly in your prompt picker — every prompt automatically checks your saved OCs, pre-quotes exact credits via `prepare_task`, and asks for your confirmation before charging:

| Prompt Name | Title | Arguments (Optional) | What It Orchestrates |
| --- | --- | --- | --- |
| `anime_character_sheet` | Anime Character Sheet | `character`, `style` | Multi-view turnaround sheet (front, side, back + expressions) via `list_my_characters` / `pick_style` → `kusa-mix` or `kusa-anima` |
| `chibi_sticker_pack` | Chibi Sticker Pack | `character`, `expressions` | 1–3 chibi reaction stickers of an OC or illustration via `emoji-workshop` |
| `outfit_swap` | Character Outfit & Pose Swap | `character`, `outfit` | Identity-preserving outfit, pose, or scene swap via `oc-editor` |
| `illust_to_video` | Illustration to Short Video | `character`, `motion` | Animate an illustration or OC into a smooth short clip via `kusa-motion` / `kusa-unlimited` |
| `character_poster` | Anime Character Poster & Cover | `character`, `title_text` | Stylish anime character poster or cover with crisp lettering via `gpt-image` |

### End-to-End Agent Workflow

```text
User request (or Slash Prompt)
  └─▶ list_my_characters / pick_style / pick_lora / create_upload_link   (Free · select OC, style, or upload local file)
        └─▶ prepare_task                                                 (Free · resolve params & exact credit quote)
              └─▶ User confirms quote
                    └─▶ create_task                                      (Charges quoted credits; streams SSE progress)
                          └─▶ get_task(wait_seconds=30..60)              (Server-side wait + SSE progress → full-res URLs)
```

### Copy & Paste to Try (3 Starter Prompts)

Paste any of these starter prompts right after connecting:

1. **Anime Character Portrait (`kusa-anima`)**
   ```text
   Use Kusart (kusa-anima) to pick a soft watercolor anime style and generate a 2:3 vertical portrait of a silver-haired shrine maiden holding a glowing paper lantern in the rain. Quote credits first.
   ```
   - Calls: `pick_style` → `enhance_prompt` → `prepare_task` → `create_task` → `get_task`

2. **Saved OC Outfit Swap & Sticker Pack (`list_my_characters` + `oc-editor` + `emoji-workshop`)**
   ```text
   List my saved Kusart characters, swap my OC into a cozy winter cafe outfit with oc-editor, and turn her into 2 cute chibi reaction stickers with emoji-workshop. Quote credits first.
   ```
   - Calls: `list_my_characters` → `prepare_task` (`oc-editor`) → `create_task` → `prepare_task` (`emoji-workshop`)

3. **Character Dance Animation (`kusa-dance`)**
   ```text
   Use Kusart (kusa-dance) to browse dance motion templates with pick_dance_template and animate my character image into a smooth 720p dance clip. Quote credits first.
   ```
   - Calls: `pick_dance_template` → `prepare_task` → `create_task` → `get_task(wait_seconds=30)`

---

## 5. Complete Tool Reference (23 Tools)

All 23 live tools ([`tools.json`](https://api.kusa.pics/api/go/mcp/tools.json)) declare complete MCP `annotations` (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) so MCP hosts distinguish safe read-only queries from billable or destructive actions.

### 5.1 Discovery, Quoting & Account Balance (Read-only · Free · 5 Tools)

| Tool | Purpose | Auth |
| --- | --- | --- |
| `list_models` | List all 17 active Kusart image & video models with slugs, summaries, and starting prices | OAuth / API Key |
| `get_model` | Fetch full parameter schema, versions, price tiers, caveats, and example payload for one model (accepts `slug` or `model`, with typo suggestions) | OAuth / API Key |
| `list_styles` | Search and filter preset art styles for `kusa-anima`, `kusa-xl`, `kusa-easy`, or `kusa-niji` | OAuth / API Key |
| `prepare_task` | Free pre-flight check: recommends models, loads last-used OAuth settings, quotes exact credits, flags missing params | OAuth / API Key |
| `get_balance` | Query remaining credits plus OAuth daily limit, today's spend, and per-task cap | OAuth / API Key |

### 5.2 Visual Pickers, OC Library & Prompt Assistance (8 Tools)

| Tool | Purpose | Auth & Cost |
| --- | --- | --- |
| `pick_style` | Interactive style gallery (or numbered preview sheet) for style-capable models | OAuth / API Key · Free |
| `pick_lora` | Browse personal LoRAs (OAuth) and featured `kusa-anima` LoRAs with auto trigger words | OAuth / API Key · Free |
| `pick_template` | Pick tested prompt templates with covers for `kusa-video`, `kusa-motion`, `kusa-flash`, `image-pro` | OAuth / API Key · Free |
| `pick_dance_template` | Browse dance/motion video templates with video previews for `kusa-dance` | OAuth / API Key · Free |
| `pick_my_image` | Pick from your own recent Kusart creations for reference, editing, stickers, or upscaling | **OAuth only** · Free |
| `list_my_characters` | List your saved Kusart characters/OCs with appearance tags and reference image URLs | **OAuth only** · Free |
| `pick_inpaint_area` | Interactive brush canvas to paint the exact mask region for `inpaint` | OAuth / API Key · Free |
| `enhance_prompt` | Expand a short idea (any language) into rich Danbooru-style tags for `kusa-anima` / `kusa-xl` | OAuth (Free) / API Key (1 credit) |

### 5.3 Generation, Comparison & Media Upload (6 Tools)

| Tool | Purpose | Auth & Cost |
| --- | --- | --- |
| `create_task` | Submit an image, edit, sticker, upscale, or video generation task using confirmed parameters (supports SSE progress) | OAuth / API Key · Billable |
| `compare_models` | Run 2–4 models side by side at their lowest tier on the same prompt (quotes before charging; supports SSE progress) | OAuth / API Key · Billable |
| `create_upload_link` | **Preferred for local/large files:** create a 15-min single-use direct HTTP multipart upload URL (`image ≤10 MB`, `audio ≤20 MB`, `video ≤50 MB`) with ready-to-run `curl_command`, bypassing base64 | OAuth / API Key · Free |
| `check_upload` | Check status of a `create_upload_link` upload (supports server-side `wait_seconds`) and retrieve the public HTTPS URL | OAuth / API Key · Read-only · Free |
| `upload_image` | Fallback base64/Data-URI upload for small local images (JPG/PNG/WebP/GIF, ≤10 MB) | OAuth / API Key · Free |
| `upload_media` | Fallback base64 upload for small local reference video/audio (≤10 MB) | OAuth / API Key · Free |

### 5.4 Task Lifecycle Control (2 Tools)

| Tool | Purpose | Annotations |
| --- | --- | --- |
| `get_task` | Retrieve status, full-resolution image/video URLs, and suggested `next_steps`; pass `wait_seconds` (up to 60s with SSE progress, 45s JSON) to wait server-side | Read-only · Free |
| `cancel_task` | Cancel a pending or running generation task | Destructive · Idempotent |

### 5.5 Watermark, Privacy & Copy Protection Settings (2 Tools)

These account settings are shared with `kusart.com`.

| Tool | Purpose | Auth & Cost |
| --- | --- | --- |
| `get_my_settings` | Read current default settings for new results (`watermark`, `public`, `copy_protection`) and whether the account can toggle watermark/privacy (membership or credit pack) | OAuth / API Key · Read-only · Free |
| `update_my_settings` | Atomically save any combination of `watermark`, `public`, and `copy_protection` defaults (legacy `set_watermark`, `set_visibility`, and `set_copy_protection` tool names remain supported as backward-compatible aliases) | OAuth / API Key · Free |

---

## 6. Discovery Endpoints & Ecosystem

| Resource | URL |
| --- | --- |
| **MCP Streamable HTTP + SSE Endpoint** | `https://api.kusa.pics/api/go/mcp` |
| **Live 23-Tool JSON Manifest** | [https://api.kusa.pics/api/go/mcp/tools.json](https://api.kusa.pics/api/go/mcp/tools.json) |
| **Interactive Setup & Live Model Catalog (8 Languages)** | [https://kusart.com/mcp](https://kusart.com/mcp) |
| **Official MCP Registry (`com.kusart/anime`)** | [https://registry.modelcontextprotocol.io/v0.1/servers?search=com.kusart](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.kusart) |
| **Server Cards (SEP-2127 & SEP-1649)** | `https://kusart.com/.well-known/mcp.json` · `https://kusart.com/.well-known/mcp/server-card.json` · `https://api.kusa.pics/.well-known/mcp.json` |
| **OAuth 2.1 Protected Resource (RFC 9728)** | `https://api.kusa.pics/.well-known/oauth-protected-resource/api/go/mcp` |
| **OAuth 2.1 Authorization Server (RFC 8414)** | `https://api.kusa.pics/.well-known/oauth-authorization-server` |
| **LLMs Full Site & API Index** | [https://kusart.com/llms.txt](https://kusart.com/llms.txt) |
| **API Keys Console** | [https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys) |
| **OAuth Connected Apps & Spending Limits** | [https://kusart.com/account/connected-apps](https://kusart.com/account/connected-apps) |
| **Kusart Agent Skills (REST CLI Pack)** | [Kazama-Inc/kusart-skills](https://github.com/Kazama-Inc/kusart-skills) |

---

## 7. Security, Spending Controls & FAQ

- **How do free credits work?**
  New Kusart accounts signing in via OAuth 2.1 automatically receive **200 free welcome credits** upon consent plus **100 free daily credits** — enough for 20+ anime illustrations right out of the box, with no credit card required.
- **Will an AI assistant accidentally drain my credits?**
  No. `prepare_task` and `compare_models` (initial call) quote exact credits before execution. With OAuth 2.1, you can also set hard **per-task** and **daily** spending caps during authorization and revoke access anytime at [kusart.com/account/connected-apps](https://kusart.com/account/connected-apps).
- **How should agents upload local images, audio, or videos?**
  Use **`create_upload_link` + `check_upload`** for local files — it issues a 15-minute single-use HTTP multipart upload URL supporting **images up to 10 MB, audio up to 20 MB, and video up to 50 MB** without stuffing megabytes of base64 into the LLM context window. If you already have a public HTTPS URL, pass it directly to `create_task`. `upload_image` / `upload_media` remain available as base64/Data-URI fallbacks (≤10 MB).
- **How does live progress work for slow images and videos?**
  When your MCP client sends `Accept: text/event-stream` with a `_meta.progressToken`, `create_task`, `get_task(wait_seconds=...)`, and `compare_models` upgrade to Streamable HTTP SSE and emit real-time `notifications/progress` frames (waiting up to 60s server-side per call). Clients without SSE support automatically receive standard `application/json` responses.
- **What permissions does OAuth 2.1 request?**
  Three scoped permissions only: `tasks:create` (run/cancel tasks), `tasks:read` (poll results, list saved characters, and browse your works), and `billing:read` (view balance and spending caps). It cannot change your password or manage other OAuth grants.
- **Why do `list_my_characters` and `pick_my_image` require OAuth?**
  They access your personal Kusart character & asset library, which requires user-scoped OAuth 2.1 rather than a B2B API key. All 17 generation models (including `kusa-dance`) work with both OAuth 2.1 and API Key (`X-API-Key`).
- **Do results have a watermark, and are they public?**
  By default, results made through MCP follow your Kusart account settings (`watermark` on; OAuth results public). Members and accounts with a credit pack balance can turn the watermark off or keep results private via `update_my_settings` (or on `kusart.com`). Copy protection is available to all accounts without a membership or credit pack. Call `get_my_settings` anytime to inspect effective settings. Over an API key connection, `is_public` and `copy_protection` follow per-request parameters only.
- **Need help or enterprise quota?**
  Visit [kusart.com/api-for-business](https://kusart.com/api-for-business) or contact `support@kusart.com`. Terms: [kusart.com/terms](https://kusart.com/terms) · Privacy: [kusart.com/privacy](https://kusart.com/privacy).

## License

[MIT](LICENSE)
