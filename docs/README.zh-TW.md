<div align="center">

# Kusart MCP Server

**[Kusart](https://kusart.com) 官方遠程 Model Context Protocol（MCP）服務**

無需本地顯卡或部署模型，直接在 **Claude**、**ChatGPT / Codex**、**Gemini**、**DeepSeek**、**Grok**、**Cursor**、**VS Code**、**Windsurf**、**Cline** 與 **OpenClaw** 中生成二次元插畫、原創角色（OC）、表情包貼紙、局部重繪（Inpaint）、4 倍超分放大與 AI 動漫視頻。

[![Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20SSE-6366f1)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/MCP%20Tools-23%20Annotated-10b981)](#5-完整工具參考23-個工具)
[![Prompts](https://img.shields.io/badge/MCP%20Prompts-5%20Built--in-8b5cf6)](#4-內置斜槓提示詞與工作流示例)
[![Models](https://img.shields.io/badge/Live%20Models-17%20Image%20%26%20Video-f59e0b)](#1-核心能力與在線模型矩陣)
[![Free Credits](https://img.shields.io/badge/Free%20Credits-200%20Welcome%20%2B%20100%2Fday-ec4899)](#2-鑑權方式與-api-key-申請指引)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%7C%20API%20Key-0ea5e9)](#2-鑑權方式與-api-key-申請指引)
[![License](https://img.shields.io/badge/License-MIT-64748b)](../LICENSE)

[![Install in Cursor](https://img.shields.io/badge/Cursor-Install%20MCP-000000?logo=cursor)](https://cursor.com/en/install-mcp?name=kusart&config=eyJ1cmwiOiJodHRwczovL2FwaS5rdXNhLnBpY3MvYXBpL2dvL21jcCJ9) [![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20MCP-0098FF?logo=visualstudiocode)](https://insiders.vscode.dev/redirect/mcp/install?name=kusart&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.kusa.pics%2Fapi%2Fgo%2Fmcp%22%7D) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.kusart%2Fanime-6366f1)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.kusart) [![Glama](https://img.shields.io/badge/Glama-Listed-14b8a6)](https://glama.ai/mcp/servers/kazama-inc/kusart-mcp-server)

[English](../README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md)

</div>

---

> **遠程 MCP 端點（Streamable HTTP + SSE）：** `https://api.kusa.pics/api/go/mcp`
>
> **免費上手：** 首次通過 OAuth 2.1 登錄即自動發放 **200 歡迎積分** + **每日 100 免費登錄積分**（生圖 8–10 積分起，無需綁卡）。
>
> **網頁版一鍵交互配置（支持 8 種語言）：** **[kusart.com/zh-TW/mcp](https://kusart.com/zh-TW/mcp)** · [English](https://kusart.com/mcp) · [日本語](https://kusart.com/ja/mcp) · [한국어](https://kusart.com/ko/mcp) · [Français](https://kusart.com/fr/mcp) · [Español](https://kusart.com/es/mcp) · [Português](https://kusart.com/pt/mcp) · [Deutsch](https://kusart.com/de/mcp)

## 目錄導航

1. [核心能力與在線模型矩陣](#1-核心能力與在線模型矩陣)
2. [鑑權方式與 API Key 申請指引](#2-鑑權方式與-api-key-申請指引)
3. [各主流模型與客戶端快速接入（點擊展開）](#3-各主流模型與客戶端快速接入點擊展開)
4. [內置斜槓提示詞與工作流示例](#4-內置斜槓提示詞與工作流示例)
5. [完整工具參考（23 個工具）](#5-完整工具參考23-個工具)
6. [自發現端點與相關生態](#6-自發現端點與相關生態)
7. [安全機制、消費上限與常見問題](#7-安全機制消費上限與常見問題)

---

## 1. 核心能力與在線模型矩陣

Kusart MCP 面向完整的二次元視覺與視頻創作鏈路，而不是簡陋的單點文生圖接口：

- **二次元與插畫生成（9 款模型）：** 內置數百種精選二次元畫風（`Kusa-Anima` 303 種畫風、`Kusa-XL` 159 種畫風），支持個人及精選角色/畫風 LoRA、高審美插畫（`Niji Journey v7`）、畫風權重融合（`Kusa-Easy`）、手繪厚塗質感（`Kusa-Krea2`）、高清晰排版與文字海報（`GPT Image`），以及快速/旗艦級出圖與改圖（`Nano Banana` / `Nano Banana Pro` / `Kusa-Mix`）。
- **AI 視頻與角色動畫（4 款模型）：** 將立繪或插畫轉爲帶音效的流暢動漫視頻（`Seedance 2.0`、`MiniMax H3`），用現成舞蹈/動作模板驅動角色跳 720p/1080p 舞蹈（`Kusa-Dance`），或進行首尾幀精準控制圖生視頻（`Kusa-Unlimited`）。
- **角色編輯、表情包、局部重繪與 4× 放大（4 款工具型模型）：** 在保持 OC 角色一致性的前提下更換服裝/姿勢/表情/背景（`OC Editor`）、給角色一鍵製作 1–3 張表情包貼紙（`Emoji Workshop`）、塗抹局部精確重畫（`Inpaint`），以及印刷級 4 倍高清超分（`Upscale`）。
- **角色庫聯動（`list_my_characters`）：** 直接讀取你在 Kusart 保存的原創角色（OC）外觀標籤與參考圖鏈接，一鍵用於三視圖、換裝、表情包、海報或動畫。
- **5 套內置斜槓提示詞（`prompts/list`）：** 在 Claude、Cursor、Codex 中直接調用 `anime_character_sheet`、`chibi_sticker_pack`、`outfit_swap`、`illust_to_video`、`character_poster` 5 個高頻創作模板。
- **Streamable HTTP SSE 實時進度流（`notifications/progress`）：** 客戶端攜帶 `Accept: text/event-stream` 與 `_meta.progressToken` 時，在 `create_task`、`get_task(wait_seconds)`、`compare_models` 期間實時推送單調遞增進度幀（SSE 下服務端單次等待最高 60 秒，普通 JSON 45 秒），告別視頻/慢圖超時。
- **預簽名直傳文件（`create_upload_link` + `check_upload`）：** 生成 15 分鐘一次性直傳地址（圖片 ≤10 MB、音頻 ≤20 MB、視頻 ≤50 MB），附帶現成 `curl` 命令，徹底繞開模型上下文裏塞 Base64 的 token 浪費。
- **對話內交互式視覺選配器與免費報價：** 支持可點擊畫風畫廊、LoRA 選擇器、視頻/舞蹈模板、個人作品庫、塗抹畫板，以及每次扣費前的免費 `prepare_task` 精確報價。

### 在線模型目錄（17 款模型）

實時版本、參數結構與最新積分檔位可通過 `list_models` 工具或訪問 [kusart.com/api-for-business/models](https://kusart.com/api-for-business/models) 查詢。

| 類別 | 模型名稱 | Slug | 核心定位 |
| --- | --- | --- | --- |
| **圖像生成** | Kusa-Anima | `kusa-anima` | 二次元插畫主力，303 種精選畫風，支持自訓與精選角色 LoRA |
| **圖像生成** | Kusa-XL | `kusa-xl` | 經典二次元插畫，159 種畫風，支持圖生圖 |
| **圖像生成** | Niji Journey v7 | `kusa-niji` | 高審美二次元插畫，單次 4 圖，支持風格參考 |
| **圖像生成** | Kusa-Mix | `kusa-mix` | 通用型圖像生成與編輯模型 |
| **圖像生成** | GPT Image | `gpt-image` | 含 **GPT Image 2.6**（`gpt-image-2.6-flare` / `gpt-image-2.6-sunburst`），精緻插畫與清晰文字排版、海報、角色卡與遊戲 UI |
| **圖像生成** | Kusa-Easy | `kusa-easy` | 按權重混合多種畫風，手繪質感，原生支持自然語言提示詞 |
| **圖像生成** | Kusa-Krea2 | `kusa-krea2` | 柔和繪畫質感插畫，適合自然語言描述 |
| **圖像生成** | Nano Banana | `kusa-flash` | 高速出圖、改圖與角色周邊風格轉換 |
| **圖像生成** | Nano Banana Pro | `image-pro` | 旗艦高精度圖像生成與複雜多圖編輯 |
| **視頻生成** | Seedance 2.0 | `kusa-video` | 支持圖片、視頻與音頻多模態參考生成，帶音效輸出 |
| **視頻生成** | MiniMax H3 | `kusa-motion` | 富有表現力的角色動作視頻，支持音頻輸出 |
| **視頻生成** | Kusa-Dance | `kusa-dance` | 角色舞蹈與動作遷移（720p / 1080p；支持 OAuth 與 API Key） |
| **視頻生成** | Kusa-Unlimited | `kusa-unlimited` | 專項動作圖生視頻，支持首幀與尾幀控制 |
| **編輯與工具** | OC Editor | `oc-editor` | 保持角色一致性的服裝、姿勢、背景與表情編輯 |
| **編輯與工具** | Emoji Workshop | `emoji-workshop` | 輸入角色圖 + 1–3 個表情符號，直接生成角色表情包貼紙 |
| **編輯與工具** | Inpaint | `inpaint` | 搭配 `pick_inpaint_area` 塗抹畫板進行局部精確重繪 |
| **編輯與工具** | Upscale | `upscale` | 最高 4 倍高清放大，保留構圖與畫風細節，適合印刷與壁紙 |

---

## 2. 鑑權方式與 API Key 申請指引

Kusart MCP 支持兩種鑑權方式，按客戶端場景自由選擇：

| 對比維度 | 方式 A：OAuth 2.1 一鍵登錄（個人推薦） | 方式 B：Kusart API Key（`X-API-Key` 請求頭） |
| --- | --- | --- |
| **接入方式** | 填 URL → 瀏覽器一鍵登錄授權（PKCE + DCR） | 攜帶請求頭 `X-API-Key: <你的 API Key>` |
| **適用場景** | Claude、Cursor、Codex、Gemini CLI 等個人交互創作 | Grok API、DeepSeek 客戶端、腳本/自動化、CI 與團隊調用 |
| **計費口徑** | 扣本人賬號積分，享站內會員價 | 按 API 門戶標價計費（優先扣 Key 綁定的專屬額度池，否則扣賬號積分） |
| **風控與管控** | 支持單次與每日積分上限，隨時在 [已連接應用](https://kusart.com/account/connected-apps) 調整或撤銷 | 隨時在 [API 密鑰管理](https://kusart.com/api-for-business/keys) 創建、禁用或輪換 |
| **個人資產與能力** | 自動發放 200 歡迎積分 + 每日 100 積分，解鎖 `list_my_characters`、`pick_my_image`、個人 LoRA、免費 `enhance_prompt` 與全部 17 款模型 | 支持全部 17 款模型含 `kusa-dance` 與公開 LoRA（`enhance_prompt` 1 積分/次；`list_my_characters`、`pick_my_image` 與個人 LoRA 僅限 OAuth） |

### 如何申請 Kusart API Key（5 步上手）

1. **登錄 Kusart 賬號：** 訪問 [https://kusart.com](https://kusart.com) 登錄或免費註冊賬號。
2. **進入 API 密鑰控制檯：** 打開 **[https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys)**（或在 API 門戶左側導航點擊 **API Keys**）。
3. **創建新密鑰：** 點擊 **Create API Key（創建 API 密鑰）**，填寫易識別的名稱（如 `mcp-deepseek` 或 `mcp-gemini`）後確認創建。
4. **立即複製並保存：** 出於安全考慮，完整密鑰在創建成功彈窗中**僅展示一次**。請立即複製並寫入本地環境變量：
   ```bash
   export KUSART_API_KEY="你的_api_key"
   ```
5. **通過 `X-API-Key` 請求頭傳入：** 在客戶端配置或 API 請求中傳入 `X-API-Key: <你的 API Key>`（注意：API Key 走 `X-API-Key`，不要填進 `Authorization: Bearer`）。後續可隨時通過 `get_balance` 查餘額，或在 [kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys) 禁用/輪換密鑰。

> **安全提醒：** 切勿將 API Key 提交到公開 Git 倉庫或在截圖中暴露。

---

## 3. 各主流模型與客戶端快速接入（點擊展開）

點擊下方任意模型或客戶端面板即可展開復制對應配置。*（GitHub Markdown 原生不支持 JS 標籤頁切換，這裏提供類 Tab 摺疊面板；如需網頁版一鍵交互 Tab，可直接使用 [kusart.com/mcp](https://kusart.com/mcp)。）*

| 模型 / 客戶端 | 傳輸協議 | 推薦鑑權方式 | 操作 |
| --- | --- | --- | --- |
| **Claude**（網頁版、桌面版、Claude Code） | 原生 Streamable HTTP | OAuth 2.1 或 `X-API-Key` | 點擊下方展開 |
| **ChatGPT & OpenAI Codex** | 原生 Streamable HTTP / Responses API | OAuth 2.1 或 `X-API-Key` | 點擊下方展開 |
| **Gemini**（Gemini CLI / Google MCP 客戶端） | 原生 Streamable HTTP（`httpUrl`） | OAuth 2.1 或 `X-API-Key` | 點擊下方展開 |
| **DeepSeek**（Cherry Studio / Cline / Claude Code） | 通過 MCP 客戶端連 Streamable HTTP | `X-API-Key` | 點擊下方展開 |
| **Grok (xAI)**（xAI Responses API / 客戶端） | 原生遠程 MCP（`type: "mcp"`） | `X-API-Key` | 點擊下方展開 |
| **Cursor** | 原生 Streamable HTTP | OAuth 2.1 或 `X-API-Key` | 點擊下方展開 |
| **VS Code (Copilot) & Windsurf** | 原生 Streamable HTTP | OAuth 2.1 或 `X-API-Key` | 點擊下方展開 |
| **任意僅支持 stdio 的 MCP 客戶端** | `mcp-remote` 橋接 | `X-API-Key` 或 OAuth | 點擊下方展開 |

<details open>
<summary><strong>🟣 Claude — Claude 網頁版、桌面端與 Claude Code</strong></summary>

#### 方式 1：Claude Code CLI（一條命令接入）
```bash
# OAuth 2.1 一鍵登錄（推薦，無需 API Key）
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# 或使用 Kusart API Key
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```
在 Claude Code 中輸入 `/mcp` 即可確認連接狀態或觸發登錄。

#### 方式 2：Claude 網頁版與桌面端
1. 打開 **Settings → Connectors → Add custom connector**。
2. 粘貼服務器地址 `https://api.kusa.pics/api/go/mcp`。
3. 使用 Kusart 賬號完成 OAuth 2.1 授權（可在授權頁設置單次與每日積分上限）。

</details>

<details>
<summary><strong>🟢 ChatGPT & OpenAI Codex</strong></summary>

#### 方式 1：OpenAI Codex CLI
```bash
codex mcp add kusart --url https://api.kusa.pics/api/go/mcp
```
或寫入 `~/.codex/config.toml`（API Key 方式）：
```toml
[mcp_servers.kusart]
url = "https://api.kusa.pics/api/go/mcp"
http_headers = { "X-API-Key" = "YOUR_KUSART_API_KEY" }
```

#### 方式 2：ChatGPT 網頁版（Connectors / Apps）
1. 打開 **Settings → Apps & Connectors → Create / Add MCP Server**。
2. 填寫 `https://api.kusa.pics/api/go/mcp`，按提示完成 OAuth 2.1 登錄。

#### 方式 3：OpenAI Responses API（遠程 MCP 工具）
```json
{
  "model": "gpt-5",
  "input": "列出 Kusart 的二次元出圖模型，並用 Kusa-Anima 報價一張 1:1 插畫。",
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
<summary><strong>🔵 Gemini — Gemini CLI 與 Google MCP 客戶端</strong></summary>

#### 方式 1：Gemini CLI（一條命令接入）
```bash
# OAuth / 默認 Streamable HTTP
gemini mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# 或使用 Kusart API Key（加 -s user 寫入全局配置）
gemini mcp add --transport http -s user kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```

#### 方式 2：手動編輯 `~/.gemini/settings.json`（或項目內 `.gemini/settings.json`）
> **注意：** Gemini CLI 配置 Streamable HTTP 服務必須使用字段名 **`httpUrl`**（不是 `url`）。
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
重啓 Gemini CLI 後輸入 `/mcp` 即可確認 `kusart` 已連接。

</details>

<details>
<summary><strong>🐳 DeepSeek — Cherry Studio、Cline / Roo Code 與 Claude Code + DeepSeek API</strong></summary>

DeepSeek 網頁對話暫未原生託管遠程 MCP 連接器，可通過支持 MCP 的客戶端搭配 DeepSeek API Key + Kusart API Key 無縫使用：

#### 方式 1：Cherry Studio / ChatWise / Open WebUI
1. 在客戶端中選擇 **DeepSeek** 模型（`deepseek-chat` 或 `deepseek-reasoner`）。
2. 進入 **設置 → MCP 服務器 → 添加服務器**。
3. 類型選擇 `Streamable HTTP`，URL 填寫 `https://api.kusa.pics/api/go/mcp`，請求頭添加：
   ```text
   X-API-Key: YOUR_KUSART_API_KEY
   ```

#### 方式 2：Cline / Roo Code（VS Code 搭配 DeepSeek 模型）
在 MCP JSON 配置文件中加入：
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

#### 方式 3：Claude Code 接入 DeepSeek Anthropic 兼容端點
```bash
export ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
export ANTHROPIC_AUTH_TOKEN="${DEEPSEEK_API_KEY}"
export ANTHROPIC_MODEL="deepseek-chat"

claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```

</details>

<details>
<summary><strong>⚫ Grok (xAI) — xAI Responses API 原生遠程 MCP 與客戶端</strong></summary>

#### 方式 1：xAI API 原生遠程 MCP 工具
xAI Responses API 支持在 `tools` 數組中直接掛載遠程 MCP 服務：
```json
{
  "model": "grok-4",
  "input": "調用 Kusart MCP 列出 kusa-anima 可用的二次元畫風。",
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

#### 方式 2：在 Cursor / Cline / Cherry Studio 中用 Grok 調用
將模型提供商切爲 Grok，並配置 Streamable HTTP 服務器：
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

寫入 `~/.cursor/mcp.json`（全局）或項目內 `.cursor/mcp.json`：

```json
{
  "mcpServers": {
    "kusart": {
      "url": "https://api.kusa.pics/api/go/mcp"
    }
  }
}
```
首次調用工具時會自動彈出瀏覽器完成 OAuth 2.1 登錄；如需改用 API Key，補充 `"headers": { "X-API-Key": "YOUR_KUSART_API_KEY" }` 即可。

</details>

<details>
<summary><strong>💻 VS Code (GitHub Copilot) 與 Windsurf</strong></summary>

#### VS Code（`.vscode/mcp.json`）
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
*（省略 `headers` 則使用 OAuth 2.1 瀏覽器登錄。）*

#### Windsurf（`~/.codeium/windsurf/mcp_config.json`）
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
<summary><strong>🔌 通用 / 僅支持 stdio 的 MCP 客戶端（通過 <code>mcp-remote</code> 橋接）</strong></summary>

若客戶端僅支持本地 `stdio` 模式，可通過官方 `mcp-remote` 一鍵橋接（需 Node.js 18+）：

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
*（去掉 `--header` 參數即可通過 `mcp-remote` 觸發 OAuth 2.1 瀏覽器登錄。）*

</details>

---

## 4. 內置斜槓提示詞與工作流示例

### 5 套內置 MCP 提示詞模板（`prompts/list`）

在支持斜槓提示詞的客戶端（Claude、Cursor、Codex 等）裏可直接選用以下 5 套官方創作工作流，全部自動查 OC、先免費報價、經你確認再下單：

| 提示詞名稱 | 標題 | 可選參數 | 自動串聯流程 |
| --- | --- | --- | --- |
| `anime_character_sheet` | Anime Character Sheet | `character`, `style` | 生成角色三視圖與表情設定集（`list_my_characters` / `pick_style` → `kusa-mix` 或 `kusa-anima`） |
| `chibi_sticker_pack` | Chibi Sticker Pack | `character`, `expressions` | 把角色或 OC 轉成 1–3 張 Q 版表情包貼紙（`emoji-workshop`） |
| `outfit_swap` | Character Outfit & Pose Swap | `character`, `outfit` | 保持角色一致性的換裝、換姿勢或換場景（`oc-editor`） |
| `illust_to_video` | Illustration to Short Video | `character`, `motion` | 讓插畫或 OC 立繪動起來生成流暢短視頻（`kusa-motion` / `kusa-unlimited`） |
| `character_poster` | Anime Character Poster & Cover | `character`, `title_text` | 生成帶清晰文字排版的二次元角色海報/封面（`gpt-image`） |

### 端到端工作流

```text
用戶說出創意需求（或直接觸發斜槓提示詞）
  └─▶ list_my_characters / pick_style / create_upload_link   （免費 · 選 OC / 挑畫風 / 直傳本地文件）
        └─▶ prepare_task                                     （免費 · 補全參數並輸出精確積分報價）
              └─▶ 用戶確認報價
                    └─▶ create_task                          （扣積分下單；支持 SSE 實時進度）
                          └─▶ get_task(wait_seconds=30..60)  （服務端長等待 + SSE 進度 → 高清原圖/視頻鏈接）
```

### 5 個立即可試的真實對話示例

1. **選畫風 + 畫二次元立繪**
   > “我想用 Kusa-Anima 畫一張雨夜提燈的銀髮巫女半身像，先打開水彩風畫廊讓我挑一個畫風，再報個價，我確認後再出圖。”
   - 自動調用：`pick_style` → `enhance_prompt` → `prepare_task` → `create_task` → `get_task`

2. **多模型並排試畫盲測**
   > “我不確定賽博朋克貓娘咖啡館海報用哪個模型最好看，幫我挑 3 個適合的模型並排試畫對比，先告訴我總價。”
   - 自動調用：`compare_models`（先報價，確認後再 `confirm=true`）

3. **讓自己的角色動起來 / 跳舞蹈視頻**
   > “從我最近在 Kusart 畫的作品裏選一張角色圖，打開舞蹈模板讓我挑一段，生成 1080p 角色跳舞視頻。”
   - 自動調用：`pick_my_image` → `pick_dance_template` → `prepare_task` → `create_task` → `get_task`

4. **OC 換裝 + 做表情包 + 4 倍印刷超分**
   > “用這張角色圖 URL，先用 OC Editor 換成冬日大衣造型，再用 Emoji Workshop 做 3 張可愛表情包，最後把主圖 4 倍放大方便打印。”
   - 自動調用：`prepare_task`（`oc-editor`）→ `create_task` → `prepare_task`（`emoji-workshop`）→ `prepare_task`（`upscale`）

5. **查詢積分餘額與 OAuth 消費上限**
   > “幫我查一下 Kusart 剩餘積分和今天的 OAuth 消費限額。”
   - 自動調用：`get_balance`

---

## 5. 完整工具參考（23 個工具）

全部 23 個在線工具（[`tools.json`](https://api.kusa.pics/api/go/mcp/tools.json)）均聲明完整的 MCP `annotations`（`readOnlyHint`、`destructiveHint`、`idempotentHint`、`openWorldHint`），客戶端可清晰區分只讀查詢與扣費/取消操作。

### 5.1 目錄查詢、報價與餘額（只讀 · 免費 · 5 個）

| 工具名 | 功能說明 | 支持鑑權 |
| --- | --- | --- |
| `list_models` | 列出全部 17 款在線圖像/視頻模型的 slug、簡介與起價 | OAuth / API Key |
| `get_model` | 查看單個模型的完整參數 Schema、版本選項、注意事項與示例（兼容 `slug` / `model` 參數並帶近似名建議） | OAuth / API Key |
| `list_styles` | 按名稱搜索/列出 `kusa-anima`、`kusa-xl`、`kusa-easy`、`kusa-niji` 預設畫風 | OAuth / API Key |
| `prepare_task` | 免費預檢與報價：按意圖推薦模型、讀取上次 OAuth 配置、算精確積分並提示缺項 | OAuth / API Key |
| `get_balance` | 查詢賬戶剩餘積分，以及 OAuth 每日上限、今日已用與單次限額 | OAuth / API Key |

### 5.2 交互式視覺選配、OC 角色庫與提示詞輔助（8 個）

| 工具名 | 功能說明 | 鑑權與費用 |
| --- | --- | --- |
| `pick_style` | 打開可點擊畫風畫廊（純文本端回編號拼圖）挑選二次元畫風 | OAuth / API Key · 免費 |
| `pick_lora` | 瀏覽個人自訓 LoRA（OAuth）與精選 `kusa-anima` LoRA，自動帶觸發詞 | OAuth / API Key · 免費 |
| `pick_template` | 爲 `kusa-video` / `kusa-motion` / `kusa-flash` / `image-pro` 選帶封面的玩法模板 | OAuth / API Key · 免費 |
| `pick_dance_template` | 瀏覽帶視頻預覽的 `kusa-dance` 舞蹈動作模板 | OAuth / API Key · 免費 |
| `pick_my_image` | 從自己的 Kusart 歷史作品選圖（用於參考圖、首尾幀、放大、表情包、改圖） | **僅 OAuth** · 免費 |
| `list_my_characters` | 列出你在 Kusart 保存的原創角色（OC），返回外觀標籤與參考圖鏈接 | **僅 OAuth** · 免費 |
| `pick_inpaint_area` | 打開交互式塗抹畫板，精準標記需要局部重繪的區域 | OAuth / API Key · 免費 |
| `enhance_prompt` | 將簡短中文/外文想法擴寫成高質量 Danbooru 標籤式提示詞 | OAuth（免費）/ API Key（1 積分） |

### 5.3 任務下單、對比試畫與素材上傳（6 個）

| 工具名 | 功能說明 | 鑑權與費用 |
| --- | --- | --- |
| `create_task` | 用已確認的參數發起生圖、改圖、表情包、超分或視頻生成任務（支持 SSE 進度） | OAuth / API Key · 按檔扣積分 |
| `compare_models` | 用同一提示詞在 2–4 個模型的最低檔並排試畫對比（先報價後確認扣費；支持 SSE 進度） | OAuth / API Key · 按總報價扣積分 |
| `create_upload_link` | **本地/大文件推薦：** 生成 15 分鐘一次性 HTTP 直傳地址（圖片 ≤10 MB、音頻 ≤20 MB、視頻 ≤50 MB），附帶現成 `curl` 命令，繞開 Base64 上下文膨脹 | OAuth / API Key · 免費 |
| `check_upload` | 查詢 `create_upload_link` 上傳狀態（支持服務端 `wait_seconds`）並獲取公開 HTTPS 鏈接 | OAuth / API Key · 只讀 · 免費 |
| `upload_image` | 兜底小圖上傳（JPG/PNG/WebP/GIF，Base64 / Data URI，最大 10 MB） | OAuth / API Key · 免費 |
| `upload_media` | 兜底小視頻/音頻上傳（MP4/MOV/MP3/WAV 等，Base64，最大 10 MB） | OAuth / API Key · 免費 |

### 5.4 任務狀態查詢與控制（2 個）

| 工具名 | 功能說明 | 註解屬性 |
| --- | --- | --- |
| `get_task` | 查詢進度、高清圖/視頻原鏈接與後續建議；支持 `wait_seconds`（SSE 最長 60 秒 / 普通 JSON 最長 45 秒）服務端等待 | 只讀 · 免費 |
| `cancel_task` | 取消排隊中或運行中的任務 | 破壞性 · 冪等 |

### 5.5 水印、公開與複製保護設置（2 個）

按 Kusart 賬號保存，和 Kusart 網站用的是同一份設置。

| 工具名 | 用途 | 鑑權與費用 |
| --- | --- | --- |
| `get_my_settings` | 查看之後生成的作品會不會加 Kusart 水印、會不會公開、有沒有複製保護，以及賬號能改哪些（會員或有積分包餘額均可去水印/設私密） | OAuth / API Key · 只讀 · 免費 |
| `update_my_settings` | 一次性保存 `watermark`、`public`、`copy_protection` 任意組合默認設置（舊工具名 `set_watermark`、`set_visibility`、`set_copy_protection` 仍保持向後兼容） | OAuth / API Key · 免費 |

---

## 6. 自發現端點與相關生態

| 資源項 | 地址 |
| --- | --- |
| **MCP Streamable HTTP + SSE 端點** | `https://api.kusa.pics/api/go/mcp` |
| **在線 23 工具 JSON 清單** | [https://api.kusa.pics/api/go/mcp/tools.json](https://api.kusa.pics/api/go/mcp/tools.json) |
| **網頁版交互配置與實時模型目錄（8 語）** | [https://kusart.com/mcp](https://kusart.com/mcp) · [繁體中文](https://kusart.com/zh-TW/mcp) · [日本語](https://kusart.com/ja/mcp) |
| **官方 MCP Registry（`com.kusart/anime`）** | [https://registry.modelcontextprotocol.io/v0.1/servers?search=com.kusart](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.kusart) |
| **靜態發現卡（SEP-2127 & SEP-1649）** | `https://kusart.com/.well-known/mcp.json` · `https://kusart.com/.well-known/mcp/server-card.json` · `https://api.kusa.pics/.well-known/mcp.json` |
| **OAuth 2.1 受保護資源元數據（RFC 9728）** | `https://api.kusa.pics/.well-known/oauth-protected-resource/api/go/mcp` |
| **OAuth 2.1 授權服務器元數據（RFC 8414）** | `https://api.kusa.pics/.well-known/oauth-authorization-server` |
| **大模型站點與 API 索引（llms.txt）** | [https://kusart.com/llms.txt](https://kusart.com/llms.txt) |
| **API 密鑰控制檯** | [https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys) |
| **OAuth 已連接應用與限額管理** | [https://kusart.com/account/connected-apps](https://kusart.com/account/connected-apps) |
| **Kusart Agent Skills（REST 命令行技能包）** | [Kazama-Inc/kusart-skills](https://github.com/Kazama-Inc/kusart-skills) |

---

## 7. 安全機制、消費上限與常見問題

- **新用戶免費積分怎麼領？**
  新賬號首次通過 OAuth 2.1 授權登錄即自動發放 **200 免費歡迎積分** + **每日 100 免費登錄積分**，無需綁卡，上手就能出 20+ 張二次元插畫。
- **AI 會不會偷偷把我的積分花光？**
  不會。`prepare_task` 與 `compare_models`（首次調用）均強制先免費報價；通過 OAuth 2.1 授權時還可直接設定**單次消費上限**和**每日消費上限**，並可隨時在 [kusart.com/account/connected-apps](https://kusart.com/account/connected-apps) 修改或一鍵撤銷授權。
- **上傳本地圖片、音頻或視頻推薦用哪個工具？**
  優先調用 **`create_upload_link` + `check_upload`**：生成 15 分鐘一次性直傳地址，支持**圖片 ≤10 MB、音頻 ≤20 MB、視頻 ≤50 MB**，完全不把 Base64 塞進大模型上下文。如果已有公開 HTTPS 鏈接，直接傳給 `create_task` 即可；`upload_image` / `upload_media` 保留作爲 ≤10 MB 的 Base64 兜底方案。
- **OAuth 2.1 會申請哪些權限？**
  僅申請三項最小權限：`tasks:create`（發起與取消生成）、`tasks:read`（查詢結果、讀取角色庫與歷史作品）、`billing:read`（查看餘額與限額），無法修改密碼或管理其他授權。
- **爲什麼 `list_my_characters` 和 `pick_my_image` 要求 OAuth 登錄？**
  它們需要讀取你的個人 Kusart 角色與作品庫，屬於用戶態能力，需 OAuth 2.1 登錄。全部 17 款生成模型（含 `kusa-dance`）均同時支持 OAuth 2.1 與 API Key。
- **生成的作品會加水印嗎？會公開嗎？**
  通過 MCP 生成的作品默認按你的 Kusart 賬號設置走（默認加水印，OAuth 結果默認公開）。會員及擁有積分包餘額的賬號均可通過 `update_my_settings` 或在 kusart.com 賬號頁關閉水印或設爲私密；複製保護對所有賬號開放。調用 `get_my_settings` 可隨時查看生效配置。用 API Key 連接時，`is_public` 與 `copy_protection` 僅按單次請求參數生效。
- **技術支持與商業額度合作**
  訪問 [kusart.com/api-for-business](https://kusart.com/api-for-business) 或發郵件至 `support@kusart.com`。服務條款：[kusart.com/terms](https://kusart.com/terms) · 隱私政策：[kusart.com/privacy](https://kusart.com/privacy)。

## 開源協議

[MIT](../LICENSE)
