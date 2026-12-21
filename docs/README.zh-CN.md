<div align="center">

# Kusart MCP Server

**[Kusart](https://kusart.com) 官方远程 Model Context Protocol（MCP）服务**

无需本地显卡或部署模型，直接在 **Claude**、**ChatGPT / Codex**、**Gemini**、**DeepSeek**、**Grok**、**Cursor**、**VS Code** 与 **Windsurf** 中生成二次元插画、原创角色（OC）、表情包贴纸、局部重绘（Inpaint）、4 倍超分放大与 AI 动漫视频。

[![Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP-6366f1)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/MCP%20Tools-22%20Annotated-10b981)](#5-完整工具参考22-个工具)
[![Models](https://img.shields.io/badge/Live%20Models-17%20Image%20%26%20Video-f59e0b)](#1-核心能力与在线模型矩阵)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%7C%20API%20Key-0ea5e9)](#2-鉴权方式与-api-key-申请指引)
[![License](https://img.shields.io/badge/License-MIT-64748b)](../LICENSE)

[English](../README.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md)

</div>

---

> **远程 MCP 端点（Streamable HTTP）：** `https://api.kusa.pics/api/go/mcp`
>
> 想要网页版一键切换 Tab 配置与实时积分报价？请访问 **[kusart.com/mcp](https://kusart.com/mcp)**（[日本語](https://kusart.com/ja/mcp)）。

## 目录导航

1. [核心能力与在线模型矩阵](#1-核心能力与在线模型矩阵)
2. [鉴权方式与 API Key 申请指引](#2-鉴权方式与-api-key-申请指引)
3. [各主流模型与客户端快速接入（点击展开）](#3-各主流模型与客户端快速接入点击展开)
4. [使用方式：完整工作流与对话示例](#4-使用方式完整工作流与对话示例)
5. [完整工具参考（22 个工具）](#5-完整工具参考22-个工具)
6. [自发现端点与相关生态](#6-自发现端点与相关生态)
7. [安全机制、消费上限与常见问题](#7-安全机制消费上限与常见问题)

---

## 1. 核心能力与在线模型矩阵

Kusart MCP 面向完整的二次元视觉与视频创作链路，而不是简陋的单点文生图接口：

- **二次元与插画生成（9 款模型）：** 内置数百种精选二次元画风（`Kusa-Anima` 303 种画风、`Kusa-XL` 159 种画风），支持个人及精选角色/画风 LoRA、高审美插画（`Niji Journey v7`）、画风权重融合（`Kusa-Easy`）、手绘厚涂质感（`Kusa-Krea2`）、高清晰排版与文字海报（`GPT Image`），以及快速/旗舰级出图与改图（`Nano Banana` / `Nano Banana Pro` / `Kusa-Mix`）。
- **AI 视频与角色动画（4 款模型）：** 将立绘或插画转为带音效的流畅动漫视频（`Seedance 2.0`、`MiniMax H3`），用现成舞蹈/动作模板驱动角色跳 720p/1080p 舞蹈（`Kusa-Dance`），或进行首尾帧精准控制图生视频（`Kusa-Unlimited`）。
- **角色编辑、表情包、局部重绘与 4× 放大（4 款工具型模型）：** 在保持 OC 角色一致性的前提下更换服装/姿势/表情/背景（`OC Editor`）、给角色一键制作 1–3 张表情包贴纸（`Emoji Workshop`）、涂抹局部精确重画（`Inpaint`），以及印刷级 4 倍高清超分（`Upscale`）。
- **对话内交互式视觉选配器：** 支持 MCP 界面的宿主客户端可直接在对话框内渲染可点击的画风画廊、LoRA 选择器、视频/舞蹈模板浏览器、个人历史作品库、局部重绘涂抹画板与多模型并排试画对比；纯文本宿主自动降级为带编号的预览拼图。
- **先免费报价、确认后再扣费：** 每次付费生成前先调免费 `prepare_task` 补全参数、读取你的 OAuth 历史偏好并算出精确积分，用户确认后再由 `create_task` 下单。

### 在线模型目录（17 款模型）

实时版本、参数结构与最新积分档位可通过 `list_models` 工具或访问 [kusart.com/api-for-business/models](https://kusart.com/api-for-business/models) 查询。

| 类别 | 模型名称 | Slug | 核心定位 |
| --- | --- | --- | --- |
| **图像生成** | Kusa-Anima | `kusa-anima` | 二次元插画主力，303 种精选画风，支持自训与精选角色 LoRA |
| **图像生成** | Kusa-XL | `kusa-xl` | 经典二次元插画，159 种画风，支持图生图 |
| **图像生成** | Niji Journey v7 | `kusa-niji` | 高审美二次元插画，单次 4 图，支持风格参考 |
| **图像生成** | Kusa-Mix | `kusa-mix` | 通用型图像生成与编辑模型 |
| **图像生成** | GPT Image | `kusa-canvas` | 含 **GPT Image 2.6**（`gpt-image-2.6-flare` / `gpt-image-2.6-sunburst`），精致插画与清晰文字排版、海报、角色卡与游戏 UI |
| **图像生成** | Kusa-Easy | `kusa-easy` | 按权重混合多种画风，手绘质感，原生支持自然语言提示词 |
| **图像生成** | Kusa-Krea2 | `kusa-krea2` | 柔和绘画质感插画，适合自然语言描述 |
| **图像生成** | Nano Banana | `kusa-flash` | 高速出图、改图与角色周边风格转换 |
| **图像生成** | Nano Banana Pro | `image-pro` | 旗舰高精度图像生成与复杂多图编辑 |
| **视频生成** | Seedance 2.0 | `kusa-video` | 支持图片、视频与音频多模态参考生成，带音效输出 |
| **视频生成** | MiniMax H3 | `kusa-motion` | 富有表现力的角色动作视频，支持音频输出 |
| **视频生成** | Kusa-Dance | `kusa-dance` | 角色舞蹈与动作迁移（720p / 1080p；支持 OAuth 与 API Key） |
| **视频生成** | Kusa-Unlimited | `kusa-unlimited` | 专项动作图生视频，支持首帧与尾帧控制 |
| **编辑与工具** | OC Editor | `oc-editor` | 保持角色一致性的服装、姿势、背景与表情编辑 |
| **编辑与工具** | Emoji Workshop | `emoji-workshop` | 输入角色图 + 1–3 个表情符号，直接生成角色表情包贴纸 |
| **编辑与工具** | Inpaint | `inpaint` | 搭配 `pick_inpaint_area` 涂抹画板进行局部精确重绘 |
| **编辑与工具** | Upscale | `upscale` | 最高 4 倍高清放大，保留构图与画风细节，适合印刷与壁纸 |

---

## 2. 鉴权方式与 API Key 申请指引

Kusart MCP 支持两种鉴权方式，按客户端场景自由选择：

| 对比维度 | 方式 A：OAuth 2.1 一键登录（个人推荐） | 方式 B：Kusart API Key（`X-API-Key` 请求头） |
| --- | --- | --- |
| **接入方式** | 填 URL → 浏览器一键登录授权（PKCE + DCR） | 携带请求头 `X-API-Key: <你的 API Key>` |
| **适用场景** | Claude、Cursor、Codex、Gemini CLI 等个人交互创作 | Grok API、DeepSeek 客户端、脚本/自动化、CI 与团队调用 |
| **计费口径** | 扣本人账号积分，享站内会员价 | 按 API 门户标价计费（优先扣 Key 绑定的专属额度池，否则扣账号积分） |
| **风控与管控** | 支持单次与每日积分上限，随时在 [已连接应用](https://kusart.com/account/connected-apps) 调整或撤销 | 随时在 [API 密钥管理](https://kusart.com/api-for-business/keys) 创建、禁用或轮换 |
| **个人资产与能力** | 解锁 `pick_my_image`、个人 LoRA、免费 `enhance_prompt` 与全部 17 款模型 | 支持全部 17 款模型含 `kusa-dance` 与公开 LoRA（`enhance_prompt` 1 积分/次；`pick_my_image` 与个人 LoRA 仅限 OAuth） |

### 如何申请 Kusart API Key（5 步上手）

1. **登录 Kusart 账号：** 访问 [https://kusart.com](https://kusart.com) 登录或免费注册账号。
2. **进入 API 密钥控制台：** 打开 **[https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys)**（或在 API 门户左侧导航点击 **API Keys**）。
3. **创建新密钥：** 点击 **Create API Key（创建 API 密钥）**，填写易识别的名称（如 `mcp-deepseek` 或 `mcp-gemini`）后确认创建。
4. **立即复制并保存：** 出于安全考虑，完整密钥在创建成功弹窗中**仅展示一次**。请立即复制并写入本地环境变量：
   ```bash
   export KUSART_API_KEY="你的_api_key"
   ```
5. **通过 `X-API-Key` 请求头传入：** 在客户端配置或 API 请求中传入 `X-API-Key: <你的 API Key>`（注意：API Key 走 `X-API-Key`，不要填进 `Authorization: Bearer`）。后续可随时通过 `get_balance` 查余额，或在 [kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys) 禁用/轮换密钥。

> **安全提醒：** 切勿将 API Key 提交到公开 Git 仓库或在截图中暴露。

---

## 3. 各主流模型与客户端快速接入（点击展开）

点击下方任意模型或客户端面板即可展开复制对应配置。*（GitHub Markdown 原生不支持 JS 标签页切换，这里提供类 Tab 折叠面板；如需网页版一键交互 Tab，可直接使用 [kusart.com/mcp](https://kusart.com/mcp)。）*

| 模型 / 客户端 | 传输协议 | 推荐鉴权方式 | 操作 |
| --- | --- | --- | --- |
| **Claude**（网页版、桌面版、Claude Code） | 原生 Streamable HTTP | OAuth 2.1 或 `X-API-Key` | 点击下方展开 |
| **ChatGPT & OpenAI Codex** | 原生 Streamable HTTP / Responses API | OAuth 2.1 或 `X-API-Key` | 点击下方展开 |
| **Gemini**（Gemini CLI / Google MCP 客户端） | 原生 Streamable HTTP（`httpUrl`） | OAuth 2.1 或 `X-API-Key` | 点击下方展开 |
| **DeepSeek**（Cherry Studio / Cline / Claude Code） | 通过 MCP 客户端连 Streamable HTTP | `X-API-Key` | 点击下方展开 |
| **Grok (xAI)**（xAI Responses API / 客户端） | 原生远程 MCP（`type: "mcp"`） | `X-API-Key` | 点击下方展开 |
| **Cursor** | 原生 Streamable HTTP | OAuth 2.1 或 `X-API-Key` | 点击下方展开 |
| **VS Code (Copilot) & Windsurf** | 原生 Streamable HTTP | OAuth 2.1 或 `X-API-Key` | 点击下方展开 |
| **任意仅支持 stdio 的 MCP 客户端** | `mcp-remote` 桥接 | `X-API-Key` 或 OAuth | 点击下方展开 |

<details open>
<summary><strong>🟣 Claude — Claude 网页版、桌面端与 Claude Code</strong></summary>

#### 方式 1：Claude Code CLI（一条命令接入）
```bash
# OAuth 2.1 一键登录（推荐，无需 API Key）
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# 或使用 Kusart API Key
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```
在 Claude Code 中输入 `/mcp` 即可确认连接状态或触发登录。

#### 方式 2：Claude 网页版与桌面端
1. 打开 **Settings → Connectors → Add custom connector**。
2. 粘贴服务器地址 `https://api.kusa.pics/api/go/mcp`。
3. 使用 Kusart 账号完成 OAuth 2.1 授权（可在授权页设置单次与每日积分上限）。

</details>

<details>
<summary><strong>🟢 ChatGPT & OpenAI Codex</strong></summary>

#### 方式 1：OpenAI Codex CLI
```bash
codex mcp add kusart --url https://api.kusa.pics/api/go/mcp
```
或写入 `~/.codex/config.toml`（API Key 方式）：
```toml
[mcp_servers.kusart]
url = "https://api.kusa.pics/api/go/mcp"
http_headers = { "X-API-Key" = "YOUR_KUSART_API_KEY" }
```

#### 方式 2：ChatGPT 网页版（Connectors / Apps）
1. 打开 **Settings → Apps & Connectors → Create / Add MCP Server**。
2. 填写 `https://api.kusa.pics/api/go/mcp`，按提示完成 OAuth 2.1 登录。

#### 方式 3：OpenAI Responses API（远程 MCP 工具）
```json
{
  "model": "gpt-5",
  "input": "列出 Kusart 的二次元出图模型，并用 Kusa-Anima 报价一张 1:1 插画。",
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
<summary><strong>🔵 Gemini — Gemini CLI 与 Google MCP 客户端</strong></summary>

#### 方式 1：Gemini CLI（一条命令接入）
```bash
# OAuth / 默认 Streamable HTTP
gemini mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# 或使用 Kusart API Key（加 -s user 写入全局配置）
gemini mcp add --transport http -s user kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```

#### 方式 2：手动编辑 `~/.gemini/settings.json`（或项目内 `.gemini/settings.json`）
> **注意：** Gemini CLI 配置 Streamable HTTP 服务必须使用字段名 **`httpUrl`**（不是 `url`）。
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
重启 Gemini CLI 后输入 `/mcp` 即可确认 `kusart` 已连接。

</details>

<details>
<summary><strong>🐳 DeepSeek — Cherry Studio、Cline / Roo Code 与 Claude Code + DeepSeek API</strong></summary>

DeepSeek 网页对话暂未原生托管远程 MCP 连接器，可通过支持 MCP 的客户端搭配 DeepSeek API Key + Kusart API Key 无缝使用：

#### 方式 1：Cherry Studio / ChatWise / Open WebUI
1. 在客户端中选择 **DeepSeek** 模型（`deepseek-chat` 或 `deepseek-reasoner`）。
2. 进入 **设置 → MCP 服务器 → 添加服务器**。
3. 类型选择 `Streamable HTTP`，URL 填写 `https://api.kusa.pics/api/go/mcp`，请求头添加：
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

#### 方式 3：Claude Code 接入 DeepSeek Anthropic 兼容端点
```bash
export ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
export ANTHROPIC_AUTH_TOKEN="${DEEPSEEK_API_KEY}"
export ANTHROPIC_MODEL="deepseek-chat"

claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```

</details>

<details>
<summary><strong>⚫ Grok (xAI) — xAI Responses API 原生远程 MCP 与客户端</strong></summary>

#### 方式 1：xAI API 原生远程 MCP 工具
xAI Responses API 支持在 `tools` 数组中直接挂载远程 MCP 服务：
```json
{
  "model": "grok-4",
  "input": "调用 Kusart MCP 列出 kusa-anima 可用的二次元画风。",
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

#### 方式 2：在 Cursor / Cline / Cherry Studio 中用 Grok 调用
将模型提供商切为 Grok，并配置 Streamable HTTP 服务器：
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

写入 `~/.cursor/mcp.json`（全局）或项目内 `.cursor/mcp.json`：

```json
{
  "mcpServers": {
    "kusart": {
      "url": "https://api.kusa.pics/api/go/mcp"
    }
  }
}
```
首次调用工具时会自动弹出浏览器完成 OAuth 2.1 登录；如需改用 API Key，补充 `"headers": { "X-API-Key": "YOUR_KUSART_API_KEY" }` 即可。

</details>

<details>
<summary><strong>💻 VS Code (GitHub Copilot) 与 Windsurf</strong></summary>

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
*（省略 `headers` 则使用 OAuth 2.1 浏览器登录。）*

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
<summary><strong>🔌 通用 / 仅支持 stdio 的 MCP 客户端（通过 <code>mcp-remote</code> 桥接）</strong></summary>

若客户端仅支持本地 `stdio` 模式，可通过官方 `mcp-remote` 一键桥接（需 Node.js 18+）：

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
*（去掉 `--header` 参数即可通过 `mcp-remote` 触发 OAuth 2.1 浏览器登录。）*

</details>

---

## 4. 使用方式：完整工作流与对话示例

接入后，直接用自然语言跟 AI 对话即可。Kusart MCP 会自动串联画风选配、免费报价、下单与轮询取图：

```text
用户说出创意需求
  └─▶ pick_style / pick_lora / pick_template   （免费 · 可视化挑画风/LoRA/模板）
        └─▶ prepare_task                       （免费 · 补全参数并输出精确积分报价）
              └─▶ 用户确认报价
                    └─▶ create_task            （扣积分下单；生图通常约 25 秒直出）
                          └─▶ get_task         （取高清原图/视频链接与后续玩法建议）
```

### 5 个立即可试的真实对话示例

1. **选画风 + 画二次元立绘**
   > “我想用 Kusa-Anima 画一张雨夜提灯的银发巫女半身像，先打开水彩风画廊让我挑一个画风，再报个价，我确认后再出图。”
   - 自动调用：`pick_style` → `enhance_prompt` → `prepare_task` → `create_task` → `get_task`

2. **多模型并排试画盲测**
   > “我不确定赛博朋克猫娘咖啡馆海报用哪个模型最好看，帮我挑 3 个适合的模型并排试画对比，先告诉我总价。”
   - 自动调用：`compare_models`（先报价，确认后再 `confirm=true`）

3. **让自己的角色动起来 / 跳舞蹈视频**
   > “从我最近在 Kusart 画的作品里选一张角色图，打开舞蹈模板让我挑一段，生成 1080p 角色跳舞视频。”
   - 自动调用：`pick_my_image` → `pick_dance_template` → `prepare_task` → `create_task` → `get_task`

4. **OC 换装 + 做表情包 + 4 倍印刷超分**
   > “用这张角色图 URL，先用 OC Editor 换成冬日大衣造型，再用 Emoji Workshop 做 3 张可爱表情包，最后把主图 4 倍放大方便打印。”
   - 自动调用：`prepare_task`（`oc-editor`）→ `create_task` → `prepare_task`（`emoji-workshop`）→ `prepare_task`（`upscale`）

5. **查询积分余额与 OAuth 消费上限**
   > “帮我查一下 Kusart 剩余积分和今天的 OAuth 消费限额。”
   - 自动调用：`get_balance`

---

## 5. 完整工具参考（22 个工具）

全部 22 个工具均声明完整的 MCP `annotations`（`readOnlyHint`、`destructiveHint`、`idempotentHint`、`openWorldHint`），客户端可清晰区分只读查询与扣费/取消操作。

### 5.1 目录查询、报价与余额（只读 · 免费）

| 工具名 | 功能说明 | 支持鉴权 |
| --- | --- | --- |
| `list_models` | 列出全部在线图像/视频模型的 slug、简介与起价 | OAuth / API Key |
| `get_model` | 查看单个模型的完整参数 Schema、版本选项、注意事项与示例请求 | OAuth / API Key |
| `list_styles` | 按名称搜索/列出 `kusa-anima`、`kusa-xl`、`kusa-easy`、`kusa-niji` 预设画风 | OAuth / API Key |
| `prepare_task` | 免费预检与报价：按意图推荐模型、读取上次 OAuth 配置、算精确积分并提示缺项 | OAuth / API Key |
| `get_balance` | 查询账户剩余积分，以及 OAuth 每日上限、今日已用与单次限额 | OAuth / API Key |

### 5.2 交互式视觉选配与提示词辅助

| 工具名 | 功能说明 | 鉴权与费用 |
| --- | --- | --- |
| `pick_style` | 打开可点击画风画廊（纯文本端回编号拼图）挑选二次元画风 | OAuth / API Key · 免费 |
| `pick_lora` | 浏览个人自训 LoRA（OAuth）与精选 `kusa-anima` LoRA，自动带触发词 | OAuth / API Key · 免费 |
| `pick_template` | 为 `kusa-video` / `kusa-motion` / `kusa-flash` / `image-pro` 选带封面的玩法模板 | OAuth / API Key · 免费 |
| `pick_dance_template` | 浏览带视频预览的 `kusa-dance` 舞蹈动作模板 | OAuth / API Key · 免费 |
| `pick_my_image` | 从自己的 Kusart 历史作品选图（用于参考图、首尾帧、放大、表情包、改图） | **仅 OAuth** · 免费 |
| `pick_inpaint_area` | 打开交互式涂抹画板，精准标记需要局部重绘的区域 | OAuth / API Key · 免费 |
| `enhance_prompt` | 将简短中文/外文想法扩写成高质量 Danbooru 标签式提示词 | OAuth（免费）/ API Key（1 积分） |

### 5.3 任务下单、对比试画与素材上传

| 工具名 | 功能说明 | 鉴权与费用 |
| --- | --- | --- |
| `create_task` | 用已确认的参数发起生图、改图、表情包、超分或视频生成任务 | OAuth / API Key · 按档扣积分 |
| `compare_models` | 用同一提示词在 2–4 个模型的最低档并排试画对比（先报价后确认扣费） | OAuth / API Key · 按总报价扣积分 |
| `upload_image` | 上传本地图片（JPG/PNG/WebP/GIF，base64，最大 10 MB）换取公开 URL | OAuth / API Key · 免费 |
| `upload_media` | 上传本地参考视频（MP4/MOV）或音频（MP3/WAV/M4A/AAC/OGG/FLAC，最大 10 MB） | OAuth / API Key · 免费 |

### 5.4 任务状态查询与控制

| 工具名 | 功能说明 | 注解属性 |
| --- | --- | --- |
| `get_task` | 轮询任务进度、获取高清图/视频原链接、缩略图与后续操作建议 | 只读 · 免费 |
| `cancel_task` | 取消排队中或运行中的任务 | 破坏性 · 幂等 |

### 5.5 水印、公开与复制保护设置

按 Kusart 账号保存，和 Kusart 网站用的是同一份设置。

| 工具名 | 用途 | 鉴权与费用 |
| --- | --- | --- |
| `get_my_settings` | 查看之后生成的作品会不会加 Kusart 水印、会不会公开、有没有复制保护，以及账号能改哪些（会员或有积分包余额均可去水印/设私密） | OAuth / API Key · 只读 · 免费 |
| `set_watermark` | 保存之后生成的作品要不要加水印（会员或有积分包余额的账号可关闭水印） | OAuth / API Key · 免费 |
| `set_visibility` | 保存之后生成的作品公开还是私密（会员或有积分包余额的账号可设为私密） | OAuth / API Key · 免费 |
| `set_copy_protection` | 保存之后生成的作品是否开启复制保护（全部账号可用，无需会员或积分包；API Key 连接时仅看单次请求参数） | OAuth / API Key · 免费 |

---

## 6. 自发现端点与相关生态

| 资源项 | 地址 |
| --- | --- |
| **MCP Streamable HTTP 端点** | `https://api.kusa.pics/api/go/mcp` |
| **网页版交互配置与实时模型目录** | [https://kusart.com/mcp](https://kusart.com/mcp) · [日本語](https://kusart.com/ja/mcp) |
| **SEP-2127 静态发现卡（双域名）** | `https://kusart.com/.well-known/mcp.json` · `https://api.kusa.pics/.well-known/mcp.json` |
| **OAuth 2.1 受保护资源元数据（RFC 9728）** | `https://api.kusa.pics/.well-known/oauth-protected-resource/api/go/mcp` |
| **OAuth 2.1 授权服务器元数据（RFC 8414）** | `https://api.kusa.pics/.well-known/oauth-authorization-server` |
| **大模型站点与 API 索引（llms.txt）** | [https://kusart.com/llms.txt](https://kusart.com/llms.txt) |
| **API 密钥控制台** | [https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys) |
| **OAuth 已连接应用与限额管理** | [https://kusart.com/account/connected-apps](https://kusart.com/account/connected-apps) |
| **Kusart Agent Skills（REST 命令行技能包）** | [Kazama-Inc/kusart-skills](https://github.com/Kazama-Inc/kusart-skills) |

---

## 7. 安全机制、消费上限与常见问题

- **AI 会不会偷偷把我的积分花光？**
  不会。`prepare_task` 与 `compare_models`（首次调用）均强制先免费报价；通过 OAuth 2.1 授权时还可直接设定**单次消费上限**和**每日消费上限**，并可随时在 [kusart.com/account/connected-apps](https://kusart.com/account/connected-apps) 修改或一键撤销授权。
- **OAuth 2.1 会申请哪些权限？**
  仅申请三项最小权限：`tasks:create`（发起与取消生成）、`tasks:read`（查询结果与浏览历史作品）、`billing:read`（查看余额与限额），无法修改密码或管理其他授权。
- **为什么 `pick_my_image` 要求 OAuth 登录？**
  `pick_my_image` 与个人 LoRA 需要读取你的个人 Kusart 作品库，属于用户态能力，需 OAuth 2.1 登录。全部 17 款生成模型（含 `kusa-dance`）均已同时支持 OAuth 2.1 与 API Key。
- **上传本地文件有多大限制？**
  `upload_image` 与 `upload_media` 支持最大 **10 MB** 的 base64 上传；更大的图片/视频/音频文件可直接传入公开 HTTPS URL。
- **技术支持与商业额度合作**
  访问 [kusart.com/api-for-business](https://kusart.com/api-for-business) 或发邮件至 `support@kusart.com`。服务条款：[kusart.com/terms](https://kusart.com/terms) · 隐私政策：[kusart.com/privacy](https://kusart.com/privacy)。
- **生成的作品会加水印吗？会公开吗？**
  通过 MCP 生成的作品默认加 Kusart 水印；用 OAuth 登录时默认也是公开的（可能出现在 Kusart 社区）。两项都按 Kusart 账号设置走，和网站用的是同一份。会员以及拥有积分包余额的账号都可以关闭水印或设为私密，可以用 `set_watermark` / `set_visibility`，也可以在 kusart.com 的账号页改；复制保护（`set_copy_protection`）对所有账号开放，无需会员或积分包。实际会怎样用 `get_my_settings` 查看，`create_task` 的结果里也有 `applied_settings`。用 API Key 连接时，`is_public` 与 `copy_protection` 仅按单次请求参数生效。不经过 MCP、直接调用 REST API 时，不传 `watermark: true` 就不加水印。

## 开源协议

[MIT](../LICENSE)
