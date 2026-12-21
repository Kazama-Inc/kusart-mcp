<div align="center">

# Kusart MCP Server

**[Kusart](https://kusart.com) 官方遠端 Model Context Protocol（MCP）服務**

無需本地顯示卡或部署模型，直接在 **Claude**、**ChatGPT / Codex**、**Gemini**、**DeepSeek**、**Grok**、**Cursor**、**VS Code** 與 **Windsurf** 中生成二次元插畫、原創角色（OC）、表情貼圖、局部重繪（Inpaint）、4 倍超解析放大與 AI 動漫影片。

[![Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP-6366f1)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/MCP%20Tools-22%20Annotated-10b981)](#5-完整工具參考22-個工具)
[![Models](https://img.shields.io/badge/Live%20Models-17%20Image%20%26%20Video-f59e0b)](#1-核心能力與線上模型矩陣)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%7C%20API%20Key-0ea5e9)](#2-驗證方式與-api-key-申請指引)
[![License](https://img.shields.io/badge/License-MIT-64748b)](../LICENSE)

[English](../README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md)

</div>

---

> **遠端 MCP 端點（Streamable HTTP）：** `https://api.kusa.pics/api/go/mcp`
>
> 想使用網頁版一鍵切換分頁與即時積分報價？請前往 **[kusart.com/mcp](https://kusart.com/mcp)**（[日本語](https://kusart.com/ja/mcp)）。

## 目錄導覽

1. [核心能力與線上模型矩陣](#1-核心能力與線上模型矩陣)
2. [驗證方式與 API Key 申請指引](#2-驗證方式與-api-key-申請指引)
3. [各大模型與用戶端快速連線（點擊展開）](#3-各大模型與用戶端快速連線點擊展開)
4. [使用方式：完整流程與對話範例](#4-使用方式完整流程與對話範例)
5. [完整工具參考（22 個工具）](#5-完整工具參考22-個工具)
6. [自動發現端點與相關生態](#6-自動發現端點與相關生態)
7. [安全機制、消費上限與常見問題](#7-安全機制消費上限與常見問題)

---

## 1. 核心能力與線上模型矩陣

Kusart MCP 為完整的二次元圖像與影片創作工作流打造，而非陽春的單一文生圖介面：

- **二次元與插畫生成（9 款模型）：** 內建數百種精選動漫畫風（`Kusa-Anima` 303 種畫風、`Kusa-XL` 159 種畫風），支援個人與精選角色/畫風 LoRA、高美感插畫（`Niji Journey v7`）、畫風權重融合（`Kusa-Easy`）、手繪質感（`Kusa-Krea2`）、高清晰文字海報與介面排版（`GPT Image`），以及高速/旗艦生圖與改圖（`Nano Banana` / `Nano Banana Pro` / `Kusa-Mix`）。
- **AI 影片與角色動畫（4 款模型）：** 將立繪或插畫轉成附帶音效的流暢動漫影片（`Seedance 2.0`、`MiniMax H3`），套用舞蹈/動作模板驅動角色跳 720p/1080p 舞蹈（`Kusa-Dance`），或精準控制首尾幀轉場（`Kusa-Unlimited`）。
- **角色編輯、貼圖、局部重繪與 4× 放大（4 款工具模型）：** 維持 OC 角色一致性更換服裝、姿勢、表情與背景（`OC Editor`）、一鍵產出 1–3 張角色表情貼圖（`Emoji Workshop`）、筆刷塗抹局部重繪（`Inpaint`），以及印刷級 4 倍高解析放大（`Upscale`）。
- **對話內互動視覺選單：** 支援 MCP 介面的用戶端可直接在對話中顯示可點擊的畫風畫廊、LoRA 選擇器、影片/舞蹈模板預覽、個人作品庫、局部重繪筆刷畫布與多模型並排對比；純文字端自動提供編號預覽拼圖。
- **先免費報價再扣點：** 付費任務皆先透過免費 `prepare_task` 解析參數、讀取你的 OAuth 上次設定並報出精確點數，經確認後才由 `create_task` 扣點執行。

### 線上模型目錄（17 款模型）

即時版本、參數結構與最新積分方案可呼叫 `list_models` 或造訪 [kusart.com/api-for-business/models](https://kusart.com/api-for-business/models)。

| 類別 | 模型名稱 | Slug | 核心特色 |
| --- | --- | --- | --- |
| **圖像生成** | Kusa-Anima | `kusa-anima` | 二次元插畫主力，303 種畫風，支援自訓與精選角色 LoRA |
| **圖像生成** | Kusa-XL | `kusa-xl` | 經典二次元插畫，159 種畫風與圖生圖 |
| **圖像生成** | Niji Journey v7 | `kusa-niji` | 高審美動漫插畫，單次產出 4 張，支援風格參考 |
| **圖像生成** | Kusa-Mix | `kusa-mix` | 全方位圖像生成與編輯模型 |
| **圖像生成** | GPT Image | `kusa-canvas` | 含 **GPT Image 2.6**（`gpt-image-2.6-flare` / `gpt-image-2.6-sunburst`），精緻插畫與清晰文字排版、海報、角色卡與遊戲 UI |
| **圖像生成** | Kusa-Easy | `kusa-easy` | 按權重混合畫風、手繪筆觸與自然語言提示詞 |
| **圖像生成** | Kusa-Krea2 | `kusa-krea2` | 柔和繪畫風插畫，適合自然語言描述 |
| **圖像生成** | Nano Banana | `kusa-flash` | 快速生成、改圖與角色周邊風格轉換 |
| **圖像生成** | Nano Banana Pro | `image-pro` | 旗艦級高精度圖像生成與複雜編輯 |
| **影片生成** | Seedance 2.0 | `kusa-video` | 支援圖片、影片、音訊多重參考生成並附帶音效輸出 |
| **影片生成** | MiniMax H3 | `kusa-motion` | 具表現力的角色動作影片與同步音效 |
| **影片生成** | Kusa-Dance | `kusa-dance` | 角色舞蹈與動作遷移（720p / 1080p；支援 OAuth 與 API Key） |
| **影片生成** | Kusa-Unlimited | `kusa-unlimited` | 專項動作圖生影片，支援首尾幀控制 |
| **編輯與工具** | OC Editor | `oc-editor` | 保持角色一致性的換裝、換姿勢、換背景與表情編輯 |
| **編輯與工具** | Emoji Workshop | `emoji-workshop` | 輸入角色圖 + 1–3 個表情符號即可產出角色表情貼圖 |
| **編輯與工具** | Inpaint | `inpaint` | 搭配 `pick_inpaint_area` 塗抹畫布進行局部精確重繪 |
| **編輯與工具** | Upscale | `upscale` | 最高 4 倍高解析放大，適合印刷、桌布與細節裁切 |

---

## 2. 驗證方式與 API Key 申請指引

Kusart MCP 支援兩種驗證方式，依用戶端自由選擇：

| 比較項目 | 方式 A：OAuth 2.1 一鍵登入（個人推薦） | 方式 B：Kusart API Key（`X-API-Key` 標頭） |
| --- | --- | --- |
| **設定方式** | 貼上 URL → 瀏覽器一鍵登入授權（PKCE + DCR） | 帶入 HTTP 標頭 `X-API-Key: <你的 API Key>` |
| **適用場景** | Claude、Cursor、Codex、Gemini CLI 等互動創作 | Grok API、DeepSeek 用戶端、自動化腳本、CI 與團隊串接 |
| **計費方式** | 扣個人帳號積分，享會員價 | 依 API 標價計費（優先扣專屬額度池，否則扣個人積分） |
| **額度管控** | 可設定單次與每日上限，於 [已連結應用程式](https://kusart.com/account/connected-apps) 管理 | 隨時於 [API 金鑰主控台](https://kusart.com/api-for-business/keys) 建立、停用或輪替 |
| **個人資產能力** | 解鎖 `pick_my_image`、個人 LoRA、免費 `enhance_prompt` 與全部 17 款模型 | 支援全部 17 款模型含 `kusa-dance` 與公開 LoRA（`enhance_prompt` 1 積分；`pick_my_image` 與個人 LoRA 限 OAuth） |

### 如何申請 Kusart API Key（5 步驟）

1. **登入 Kusart：** 前往 [https://kusart.com](https://kusart.com) 登入或免費註冊帳號。
2. **開啟 API 金鑰頁面：** 前往 **[https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys)**（或由 API 入口點選 **API Keys**）。
3. **建立金鑰：** 點擊 **Create API Key**，輸入易於辨識的名稱（如 `mcp-gemini` 或 `mcp-deepseek`）並送出。
4. **立即複製保存：** 基於安全考量，完整金鑰**僅顯示一次**，請立即複製並存入環境變數：
   ```bash
   export KUSART_API_KEY="your_api_key_here"
   ```
5. **以 `X-API-Key` 標頭傳遞：** 在用戶端或 API 請求中設定 `X-API-Key: <你的 API Key>`（勿填入 `Authorization: Bearer`）。可隨時用 `get_balance` 查詢餘額，或於金鑰頁面停用/更換。

> **安全提示：** 請勿將 API Key 提交至公開程式碼庫或分享含金鑰的截圖。

---

## 3. 各大模型與用戶端快速連線（點擊展開）

點擊下方任一面板即可展開對應設定。*（GitHub Markdown 不執行 JS 分頁切換，本文件以折疊面板模擬分頁體驗；如需網頁互動式分頁，請使用 [kusart.com/mcp](https://kusart.com/mcp)。）*

| 模型 / 用戶端 | 傳輸協定 | 建議驗證 | 操作 |
| --- | --- | --- | --- |
| **Claude**（網頁版、桌面版、Claude Code） | 原生 Streamable HTTP | OAuth 2.1 或 `X-API-Key` | 點擊展開 |
| **ChatGPT & OpenAI Codex** | 原生 Streamable HTTP / Responses API | OAuth 2.1 或 `X-API-Key` | 點擊展開 |
| **Gemini**（Gemini CLI / Google MCP 用戶端） | 原生 Streamable HTTP（`httpUrl`） | OAuth 2.1 或 `X-API-Key` | 點擊展開 |
| **DeepSeek**（Cherry Studio / Cline / Claude Code） | 透過 MCP 用戶端連線 | `X-API-Key` | 點擊展開 |
| **Grok (xAI)**（xAI Responses API / 用戶端） | 原生遠端 MCP（`type: "mcp"`） | `X-API-Key` | 點擊展開 |
| **Cursor** | 原生 Streamable HTTP | OAuth 2.1 或 `X-API-Key` | 點擊展開 |
| **VS Code (Copilot) & Windsurf** | 原生 Streamable HTTP | OAuth 2.1 或 `X-API-Key` | 點擊展開 |
| **僅支援 stdio 的通用 MCP 用戶端** | `mcp-remote` 橋接 | `X-API-Key` 或 OAuth | 點擊展開 |

<details open>
<summary><strong>🟣 Claude — Claude 網頁版、桌面端與 Claude Code</strong></summary>

#### 方式 1：Claude Code CLI
```bash
# OAuth 2.1 登入（推薦，免 API Key）
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# 或使用 API Key
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```
在 Claude Code 內輸入 `/mcp` 即可驗證狀態或登入。

#### 方式 2：Claude 網頁版與桌面端
1. 開啟 **Settings → Connectors → Add custom connector**。
2. 貼上 `https://api.kusa.pics/api/go/mcp`。
3. 透過 OAuth 2.1 登入 Kusart 帳號並可選擇設定單次/每日額度上限。

</details>

<details>
<summary><strong>🟢 ChatGPT & OpenAI Codex</strong></summary>

#### 方式 1：OpenAI Codex CLI
```bash
codex mcp add kusart --url https://api.kusa.pics/api/go/mcp
```
或於 `~/.codex/config.toml` 使用 API Key：
```toml
[mcp_servers.kusart]
url = "https://api.kusa.pics/api/go/mcp"
http_headers = { "X-API-Key" = "YOUR_KUSART_API_KEY" }
```

#### 方式 2：ChatGPT 網頁版（Connectors / Apps）
1. 開啟 **Settings → Apps & Connectors → Create / Add MCP Server**。
2. 輸入 `https://api.kusa.pics/api/go/mcp` 並完成 OAuth 2.1 登入。

#### 方式 3：OpenAI Responses API（遠端 MCP 工具）
```json
{
  "model": "gpt-5",
  "input": "列出 Kusart 動漫模型，並以 Kusa-Anima 報價一張 1:1 插畫。",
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
<summary><strong>🔵 Gemini — Gemini CLI 與 Google MCP 用戶端</strong></summary>

#### 方式 1：Gemini CLI
```bash
# OAuth / 預設 Streamable HTTP
gemini mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# 或使用 API Key（加 -s user 存為全域設定）
gemini mcp add --transport http -s user kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```

#### 方式 2：手動編輯 `~/.gemini/settings.json`
> **重要：** Gemini CLI 的 Streamable HTTP 欄位為 **`httpUrl`**（非 `url`）。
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
重新啟動 Gemini CLI 並輸入 `/mcp` 即可確認連線。

</details>

<details>
<summary><strong>🐳 DeepSeek — Cherry Studio、Cline / Roo Code 與 Claude Code + DeepSeek API</strong></summary>

DeepSeek 網頁版尚未內建遠端 MCP 連接器，請透過支援 MCP 的用戶端搭配 DeepSeek API + Kusart API Key 連線：

#### 方式 1：Cherry Studio / ChatWise / Open WebUI
1. 選擇 **DeepSeek** 模型（`deepseek-chat` 或 `deepseek-reasoner`）。
2. 前往 **Settings → MCP Servers → Add Server**。
3. 類型選 `Streamable HTTP`，URL 填 `https://api.kusa.pics/api/go/mcp`，並加上標頭：
   ```text
   X-API-Key: YOUR_KUSART_API_KEY
   ```

#### 方式 2：Cline / Roo Code（VS Code 搭配 DeepSeek）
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

#### 方式 3：Claude Code 搭配 DeepSeek Anthropic 相容端點
```bash
export ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
export ANTHROPIC_AUTH_TOKEN="${DEEPSEEK_API_KEY}"
export ANTHROPIC_MODEL="deepseek-chat"

claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```

</details>

<details>
<summary><strong>⚫ Grok (xAI) — xAI Responses API 原生遠端 MCP 與用戶端</strong></summary>

#### 方式 1：xAI API 原生遠端 MCP 工具
```json
{
  "model": "grok-4",
  "input": "使用 Kusart MCP 列出 kusa-anima 可用的二次元畫風。",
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

#### 方式 2：於 Cursor / Cline / Cherry Studio 使用 Grok
將 LLM 切換為 Grok，並設定 Streamable HTTP 伺服器：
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

加入 `~/.cursor/mcp.json`（全域）或 `.cursor/mcp.json`（專案）：

```json
{
  "mcpServers": {
    "kusart": {
      "url": "https://api.kusa.pics/api/go/mcp"
    }
  }
}
```
首次呼叫時自動開啟瀏覽器進行 OAuth 2.1 登入；若改用 API Key，加入 `"headers": { "X-API-Key": "YOUR_KUSART_API_KEY" }`。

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
*（省略 `headers` 即可使用 OAuth 2.1 登入。）*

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
<summary><strong>🔌 通用 / 僅支援 stdio 的 MCP 用戶端（透過 <code>mcp-remote</code>）</strong></summary>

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
*（移除 `--header` 參數可改走 OAuth 2.1 瀏覽器登入。）*

</details>

---

## 4. 使用方式：完整流程與對話範例

```text
自然語言描述需求
  └─▶ pick_style / pick_lora / pick_template   （免費 · 視覺化選擇畫風/LoRA/模板）
        └─▶ prepare_task                       （免費 · 解析參數並輸出精確報價）
              └─▶ 確認報價
                    └─▶ create_task            （扣點下單；圖片約 25 秒直出）
                          └─▶ get_task         （取得高解析原圖/影片連結與後續建議）
```

### 立即試試這些提示詞

1. **挑選畫風並生成二次元插畫：** *「用 Kusa-Anima 先打開水彩畫風畫廊讓我選一個，再幫我報價一張雨夜提燈銀髮巫女插畫，我確認後就生成。」*（`pick_style` → `enhance_prompt` → `prepare_task` → `create_task` → `get_task`）
2. **多模型並排盲測對比：** *「我不確定賽博龐克貓娘咖啡廳海報用哪款模型最好看，挑 3 個模型並排試畫，先給我總報價。」*（`compare_models`）
3. **角色舞蹈影片：** *「從我最近的 Kusart 作品選一張角色圖，讓我挑一段舞蹈模板並生成 1080p 影片。」*（`pick_my_image` → `pick_dance_template` → `prepare_task` → `create_task`）
4. **OC 換裝、貼圖與 4 倍放大：** *「用 OC Editor 把這張角色換上冬日大衣，用 Emoji Workshop 做 3 張可愛表情貼圖，再把主圖放大 4 倍。」*（`oc-editor` → `emoji-workshop` → `upscale`）
5. **查詢餘額與消費上限：** *「幫我查一下 Kusart 剩餘積分與今天的 OAuth 消費上限。」*（`get_balance`）

---

## 5. 完整工具參考（22 個工具）

所有 22 個工具皆具備完整 MCP `annotations`（`readOnlyHint`、`destructiveHint`、`idempotentHint`、`openWorldHint`）。

### 5.1 目錄查詢、報價與餘額（唯讀 · 免費）

| 工具名 | 功能說明 | 驗證方式 |
| --- | --- | --- |
| `list_models` | 列出全部線上圖像/影片模型、slug、簡介與起價 | OAuth / API Key |
| `get_model` | 查詢單一模型的完整參數 Schema、版本、注意事項與範例 | OAuth / API Key |
| `list_styles` | 搜尋 `kusa-anima` / `kusa-xl` / `kusa-easy` / `kusa-niji` 預設畫風 | OAuth / API Key |
| `prepare_task` | 免費預檢：推薦模型、載入上次 OAuth 設定、精確報價並標示缺項 | OAuth / API Key |
| `get_balance` | 查詢剩餘積分與 OAuth 每日/單次限額 | OAuth / API Key |

### 5.2 視覺選配器與提示詞輔助

| 工具名 | 功能說明 | 驗證與費用 |
| --- | --- | --- |
| `pick_style` | 互動式畫風畫廊（或編號預覽拼圖） | OAuth / API Key · 免費 |
| `pick_lora` | 挑選個人 LoRA（OAuth）或精選 `kusa-anima` LoRA 並自動加觸發詞 | OAuth / API Key · 免費 |
| `pick_template` | 挑選 `kusa-video` / `kusa-motion` / `kusa-flash` / `image-pro` 玩法模板 | OAuth / API Key · 免費 |
| `pick_dance_template` | 瀏覽附影片預覽的 `kusa-dance` 舞蹈模板 | OAuth / API Key · 免費 |
| `pick_my_image` | 從個人 Kusart 歷史作品挑圖作為參考/編輯/放大素材 | **限 OAuth** · 免費 |
| `pick_inpaint_area` | 開啟筆刷畫布塗抹局部重繪區域 | OAuth / API Key · 免費 |
| `enhance_prompt` | 將簡短想法擴寫為 Danbooru 標籤提示詞 | OAuth（免費）/ API Key（1 積分） |

### 5.3 生成、對比與素材上傳

| 工具名 | 功能說明 | 驗證與費用 |
| --- | --- | --- |
| `create_task` | 以確認後的參數建立圖像、編輯、貼圖、放大或影片任務 | OAuth / API Key · 計費 |
| `compare_models` | 以最低檔並排試畫 2–4 款模型（先報價確認後扣費） | OAuth / API Key · 計費 |
| `upload_image` | 上傳本地圖片（JPG/PNG/WebP/GIF，最大 10 MB）換取公開網址 | OAuth / API Key · 免費 |
| `upload_media` | 上傳本地參考影片（MP4/MOV）或音訊（MP3/WAV/M4A/AAC/OGG/FLAC，最大 10 MB） | OAuth / API Key · 免費 |

### 5.4 任務狀態控制

| 工具名 | 功能說明 | 標註 |
| --- | --- | --- |
| `get_task` | 查詢進度、高解析圖/影片網址與後續操作建議 | 唯讀 · 免費 |
| `cancel_task` | 取消排隊中或執行中的任務 | 破壞性 · 冪等 |

### 5.5 水印、公開與複製保護設置

按 Kusart 賬號保存，和 Kusart 網站用的是同一份設置。

| 工具名稱 | 用途 | 驗證與費用 |
| --- | --- | --- |
| `get_my_settings` | 查看之後生成的作品會不會加 Kusart 水印、會不會公開、有沒有複製保護，以及賬號能改哪些（會員或有積分包餘額皆可去水印/設私密） | OAuth / API Key · 唯讀 · 免費 |
| `set_watermark` | 保存之後生成的作品要不要加水印（會員或有積分包餘額的賬號可關閉水印） | OAuth / API Key · 免費 |
| `set_visibility` | 保存之後生成的作品公開還是私密（會員或有積分包餘額的賬號可設為私密） | OAuth / API Key · 免費 |
| `set_copy_protection` | 保存之後生成的作品是否開啟複製保護（全部賬號可用，無需會員或積分包；API Key 連線時僅看單次請求參數） | OAuth / API Key · 免費 |

---

## 6. 自動發現端點與相關生態

| 項目 | 網址 |
| --- | --- |
| **MCP Streamable HTTP 端點** | `https://api.kusa.pics/api/go/mcp` |
| **互動設定頁與即時模型目錄** | [https://kusart.com/mcp](https://kusart.com/mcp) · [日本語](https://kusart.com/ja/mcp) |
| **SEP-2127 靜態發現卡（雙網域）** | `https://kusart.com/.well-known/mcp.json` · `https://api.kusa.pics/.well-known/mcp.json` |
| **OAuth 2.1 受保護資源中繼資料（RFC 9728）** | `https://api.kusa.pics/.well-known/oauth-protected-resource/api/go/mcp` |
| **OAuth 2.1 授權伺服器中繼資料（RFC 8414）** | `https://api.kusa.pics/.well-known/oauth-authorization-server` |
| **LLMs 索引（llms.txt）** | [https://kusart.com/llms.txt](https://kusart.com/llms.txt) |
| **API 金鑰主控台** | [https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys) |
| **OAuth 已連結應用程式** | [https://kusart.com/account/connected-apps](https://kusart.com/account/connected-apps) |
| **Kusart Agent Skills（REST CLI）** | [Kazama-Inc/kusart-skills](https://github.com/Kazama-Inc/kusart-skills) |

---

## 7. 安全機制、消費上限與常見問題

- **AI 會不會不小心把點數花光？** 不會。付費操作前皆先透過免費 `prepare_task` 報價，OAuth 2.1 亦支援設定單次與每日消費上限，隨時可至 [kusart.com/account/connected-apps](https://kusart.com/account/connected-apps) 調整或撤銷。
- **OAuth 2.1 申請哪些權限？** 僅申請 `tasks:create`、`tasks:read`、`billing:read` 三項最小權限，無法更改密碼或管理其他授權。
- **為何 `pick_my_image` 需 OAuth 登入？** `pick_my_image` 與個人 LoRA 需讀取個人 Kusart 作品庫，須使用 OAuth 2.1；全部 17 款生成模型（含 `kusa-dance`）皆同時支援 OAuth 2.1 與 API Key。
- **檔案上傳大小限制？** `upload_image` / `upload_media` 支援最大 **10 MB** base64 上傳；更大檔案請直接提供公開 HTTPS 網址。
- **支援與聯繫：** [kusart.com/api-for-business](https://kusart.com/api-for-business) · `support@kusart.com` · [服務條款](https://kusart.com/terms) · [隱私政策](https://kusart.com/privacy)。
- **生成的作品會加水印嗎？會公開嗎？**
  透過 MCP 生成的作品默認加 Kusart 水印；用 OAuth 登錄時默認也是公開的（可能出現在 Kusart 社區）。兩項都按 Kusart 賬號設置走，和網站用的是同一份。會員及擁有積分包餘額的賬號皆可關閉水印或設為私密，可以用 `set_watermark` / `set_visibility`，也可以在 kusart.com 的賬號頁改；複製保護（`set_copy_protection`）開放全部賬號使用，無需會員或積分包。實際會怎樣用 `get_my_settings` 查看，`create_task` 的結果裡也有 `applied_settings`。用 API Key 連接時，`is_public` 與 `copy_protection` 僅依單次請求參數生效。不經過 MCP、直接調用 REST API 時，不傳 `watermark: true` 就不加水印。

## 授權條款

[MIT](../LICENSE)
