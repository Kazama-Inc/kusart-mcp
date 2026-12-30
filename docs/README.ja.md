<div align="center">

# Kusart MCP Server

**[Kusart](https://kusart.com) 公式リモート Model Context Protocol（MCP）サーバー**

ローカル GPU やモデルの導入は不要。**Claude**・**ChatGPT / Codex**・**Gemini**・**DeepSeek**・**Grok**・**Cursor**・**VS Code**・**Windsurf**・**Cline**・**OpenClaw** から直接、アニメイラスト・オリジナルキャラクター（OC）・スタンプ・部分再描画（インペイント）・4倍アップスケール・AIアニメ動画を生成できます。

[![Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20SSE-6366f1)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/MCP%20Tools-23%20Annotated-10b981)](#5-全23ツールリファレンス)
[![Prompts](https://img.shields.io/badge/MCP%20Prompts-5%20Built--in-8b5cf6)](#4-使い方ワークフローと組み込みプロンプト)
[![Models](https://img.shields.io/badge/Live%20Models-17%20Image%20%26%20Video-f59e0b)](#1-主な機能と対応モデル一覧)
[![Free Credits](https://img.shields.io/badge/Free%20Credits-200%20Welcome%20%2B%20100%2Fday-ec4899)](#2-認証方式と-api-キーの取得方法)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%7C%20API%20Key-0ea5e9)](#2-認証方式と-api-キーの取得方法)
[![License](https://img.shields.io/badge/License-MIT-64748b)](../LICENSE)

[![Install in Cursor](https://img.shields.io/badge/Cursor-Install%20MCP-000000?logo=cursor)](https://cursor.com/en/install-mcp?name=kusart&config=eyJ1cmwiOiJodHRwczovL2FwaS5rdXNhLnBpY3MvYXBpL2dvL21jcCJ9) [![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20MCP-0098FF?logo=visualstudiocode)](https://insiders.vscode.dev/redirect/mcp/install?name=kusart&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.kusa.pics%2Fapi%2Fgo%2Fmcp%22%7D) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.kusart%2Fanime-6366f1)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.kusart) [![Glama](https://img.shields.io/badge/Glama-Listed-14b8a6)](https://glama.ai/mcp/servers/kazama-inc/kusart-mcp-server)

[English](../README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **日本語** · [한국어](README.ko.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md)

</div>

---

> **リモート MCP エンドポイント（Streamable HTTP + SSE）：** `https://api.kusa.pics/api/go/mcp`
>
> **無料で開始：** 初回 OAuth 2.1 サインインで **200 ウェルカムクレジット** + **毎日 100 クレジット** を自動付与（クレカ不要・画像生成は 8〜10 クレジットから）。
>
> **8言語インタラクティブ設定ガイド：** **[kusart.com/ja/mcp](https://kusart.com/ja/mcp)** · [English](https://kusart.com/mcp) · [繁體中文](https://kusart.com/zh-TW/mcp) · [한국어](https://kusart.com/ko/mcp)

## 目次

1. [主な機能と対応モデル一覧](#1-主な機能と対応モデル一覧)
2. [認証方式と API キーの取得方法](#2-認証方式と-api-キーの取得方法)
3. [AI モデル・クライアント別クイック接続（クリックで展開）](#3-ai-モデルクライアント別クイック接続クリックで展開)
4. [使い方：ワークフローと組み込みプロンプト](#4-使い方ワークフローと組み込みプロンプト)
5. [全23ツールリファレンス](#5-全23ツールリファレンス)
6. [ディスカバリーエンドポイントと関連リンク](#6-ディスカバリーエンドポイントと関連リンク)
7. [セキュリティ・上限設定・よくある質問](#7-セキュリティ上限設定よくある質問)

---

## 1. 主な機能と対応モデル一覧

Kusart MCP は単なるテキスト画像生成ラッパーではなく、アニメ・イラスト制作の一連の工程をチャット内で完結できます。

- **アニメ・イラスト生成（9モデル）：** 数百種類の画風（`Kusa-Anima` 303種、`Kusa-XL` 159種）、個人・公式 LoRA、高審美イラスト（`Niji Journey v7`）、画風ブレンド（`Kusa-Easy`）、絵画調イラスト（`Kusa-Krea2`）、ポスター・UI向けの鮮明な文字描画（`GPT Image`）、高速・フラッグシップ編集（`Nano Banana` / `Nano Banana Pro` / `Kusa-Mix`）。
- **AI 動画・キャラクターアニメーション（4モデル）：** 音声付きのアニメ動画生成（`Seedance 2.0`、`MiniMax H3`）、ダンス・モーションテンプレートによる 720p/1080p キャラクターダンス（`Kusa-Dance`）、始点・終点フレーム指定の動画生成（`Kusa-Unlimited`）。
- **キャラ編集・スタンプ・インペイント・4倍拡大（4モデル）：** キャラの一貫性を保ったまま衣装・ポーズ・表情・背景を変更（`OC Editor`）、キャラ画像と絵文字1〜3個からスタンプ生成（`Emoji Workshop`）、ブラシ指定の部分再描画（`Inpaint`）、印刷品質の最大4倍アップスケール（`Upscale`）。
- **チャット内インタラクティブ UI ピッカー：** 対応ホストでは画風ギャラリー、LoRA ピッカー、動画・ダンステンプレート、自分の作品ギャラリー、インペイント用ブラシキャンバス、複数モデル並列比較がチャット内で直接操作できます。テキスト専用ホストでは番号付きプレビューシートを自動返却します。
- **課金前の無料見積もり：** すべての有料生成前に無料の `prepare_task` で設定補完と正確なクレジット見積もりを行い、ユーザー承認後にのみ `create_task` で課金されます。

### 対応モデル一覧（17モデル）

最新のバージョン・パラメータ・クレジット単価は `list_models` または [kusart.com/api-for-business/models](https://kusart.com/api-for-business/models) をご確認ください。

| カテゴリ | モデル名 | Slug | 特長 |
| --- | --- | --- | --- |
| **画像** | Kusa-Anima | `kusa-anima` | アニメイラスト主力。303種の画風と自作・注目キャラクター LoRA 対応 |
| **画像** | Kusa-XL | `kusa-xl` | 定番アニメイラスト。159種の画風と img2img 対応 |
| **画像** | Niji Journey v7 | `kusa-niji` | 高審美アニメイラスト。1回4枚生成、スタイル参照対応 |
| **画像** | Kusa-Mix | `kusa-mix` | 汎用画像生成・編集モデル |
| **画像** | GPT Image | `gpt-image` | **GPT Image 2.6**（`gpt-image-2.6-flare` / `gpt-image-2.6-sunburst`）対応。緻密なイラストとポスター・キャラカード・UI向けの鮮明な文字描画 |
| **画像** | Kusa-Easy | `kusa-easy` | 重み付き画風ブレンド・手描き調・自然言語プロンプト対応 |
| **画像** | Kusa-Krea2 | `kusa-krea2` | 自然言語から柔らかい絵画調イラストを生成 |
| **画像** | Nano Banana | `kusa-flash` | 高速生成・編集・グッズ風スタイル変換 |
| **画像** | Nano Banana Pro | `image-pro` | 高精度フラッグシップ画像生成・複雑編集 |
| **動画** | Seedance 2.0 | `kusa-video` | 画像・動画・音声リファレンス対応、音声付き動画生成 |
| **動画** | MiniMax H3 | `kusa-motion` | 表現力豊かなキャラクターモーション＋音声出力 |
| **動画** | Kusa-Dance | `kusa-dance` | キャラ画像＋ダンス動画でダンス動画生成（720p/1080p・OAuth / API Key対応） |
| **動画** | Kusa-Unlimited | `kusa-unlimited` | 始点・終点フレーム制御対応の特化型 img2vid |
| **編集・補助** | OC Editor | `oc-editor` | キャラの一貫性を保ったまま衣装・ポーズ・背景・表情を編集 |
| **編集・補助** | Emoji Workshop | `emoji-workshop` | キャラ画像と絵文字1〜3個からスタンプ用表情を生成 |
| **編集・補助** | Inpaint | `inpaint` | `pick_inpaint_area` ブラシマスクで指定箇所のみ再描画 |
| **編集・補助** | Upscale | `upscale` | 印刷・壁紙向けに最大4倍の高解像度化 |

---

## 2. 認証方式と API キーの取得方法

| 比較項目 | 方式 A：OAuth 2.1 サインイン（個人利用推奨） | 方式 B：Kusart API キー（`X-API-Key` ヘッダー） |
| --- | --- | --- |
| **接続手順** | URL を貼り付けてブラウザでログイン（PKCE + DCR） | HTTP ヘッダー `X-API-Key: <APIキー>` を送信 |
| **主な用途** | Claude、Cursor、Codex、Gemini CLI などの対話利用 | Grok API、DeepSeek クライアント、自動化スクリプト、CI |
| **料金** | アカウント／会員価格 | API 標準価格（専用枠または個人クレジットから消費） |
| **上限・管理** | [連携アプリ管理](https://kusart.com/account/connected-apps) で1回・1日上限を設定・即時解除 | [API キー管理](https://kusart.com/api-for-business/keys) で発行・無効化・ローテーション |
| **個人機能** | `pick_my_image`・個人 LoRA・無料 `enhance_prompt`・全17モデル利用可 | `kusa-dance` を含む全17モデル・公開 LoRA 利用可（`enhance_prompt` は1クレジット、`pick_my_image` と個人 LoRA は OAuth 専用） |

### Kusart API キーの取得手順（5ステップ）

1. **Kusart にログイン：** [https://kusart.com](https://kusart.com) でサインイン（未登録の場合は無料作成）。
2. **API キー管理画面を開く：** **[https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys)** にアクセスします。
3. **新規キーを作成：** **Create API Key** をクリックし、分かりやすいラベル（例：`mcp-gemini`、`mcp-deepseek`）を入力して作成します。
4. **その場でコピー＆保存：** セキュリティ上、完全なキーは作成時に**1回だけ**表示されます。すぐにコピーして環境変数に保存してください：
   ```bash
   export KUSART_API_KEY="your_api_key_here"
   ```
5. **`X-API-Key` ヘッダーで送信：** クライアント設定や API 呼び出しに `X-API-Key: <APIキー>` を指定します（`Authorization: Bearer` ではありません）。残高は `get_balance` で随時確認できます。

> **注意：** API キーを公開リポジトリにコミットしたり、スクリーンショットに含めたりしないでください。

---

## 3. AI モデル・クライアント別クイック接続（クリックで展開）

各クライアントをクリックするとそのままコピーできる設定が開きます。*（GitHub Markdown は JS タブ非対応のため折りたたみパネルを採用しています。インタラクティブなタブ切り替えは [kusart.com/ja/mcp](https://kusart.com/ja/mcp) をご利用ください。）*

| AI モデル / クライアント | 通信方式 | 推奨認証 | 操作 |
| --- | --- | --- | --- |
| **Claude**（Web / Desktop / Claude Code） | ネイティブ Streamable HTTP | OAuth 2.1 または `X-API-Key` | 下をクリック |
| **ChatGPT & OpenAI Codex** | Streamable HTTP / Responses API | OAuth 2.1 または `X-API-Key` | 下をクリック |
| **Gemini**（Gemini CLI / Google MCP） | Streamable HTTP（`httpUrl`） | OAuth 2.1 または `X-API-Key` | 下をクリック |
| **DeepSeek**（Cherry Studio / Cline / Claude Code） | MCP クライアント経由 HTTP | `X-API-Key` | 下をクリック |
| **Grok (xAI)**（xAI Responses API / クライアント） | ネイティブ Remote MCP（`type: "mcp"`） | `X-API-Key` | 下をクリック |
| **Cursor** | ネイティブ Streamable HTTP | OAuth 2.1 または `X-API-Key` | 下をクリック |
| **VS Code (Copilot) & Windsurf** | ネイティブ Streamable HTTP | OAuth 2.1 または `X-API-Key` | 下をクリック |
| **stdio 専用 MCP クライアント全般** | `mcp-remote` ブリッジ | `X-API-Key` または OAuth | 下をクリック |

<details open>
<summary><strong>🟣 Claude — Claude Web・Desktop・Claude Code</strong></summary>

#### 方法 1：Claude Code CLI
```bash
# OAuth 2.1 ログイン（推奨・APIキー不要）
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# または API キー指定
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```
Claude Code 内で `/mcp` を実行して接続状態を確認できます。

#### 方法 2：Claude Web / Desktop
1. **Settings → Connectors → Add custom connector** を開きます。
2. URL に `https://api.kusa.pics/api/go/mcp` を入力します。
3. OAuth 2.1 で Kusart アカウントにサインインします。

</details>

<details>
<summary><strong>🟢 ChatGPT & OpenAI Codex</strong></summary>

#### 方法 1：OpenAI Codex CLI
```bash
codex mcp add kusart --url https://api.kusa.pics/api/go/mcp
```
API キーを使う場合は `~/.codex/config.toml` に追加：
```toml
[mcp_servers.kusart]
url = "https://api.kusa.pics/api/go/mcp"
http_headers = { "X-API-Key" = "YOUR_KUSART_API_KEY" }
```

#### 方法 2：ChatGPT Web（Connectors / Apps）
1. **Settings → Apps & Connectors → Create / Add MCP Server** を開きます。
2. `https://api.kusa.pics/api/go/mcp` を入力し、OAuth 2.1 で認証します。

#### 方法 3：OpenAI Responses API（Remote MCP Tool）
```json
{
  "model": "gpt-5",
  "input": "Kusart のアニメモデル一覧を取得し、Kusa-Anima で 1:1 イラストの見積もりを出して。",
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
<summary><strong>🔵 Gemini — Gemini CLI・Google MCP クライアント</strong></summary>

#### 方法 1：Gemini CLI（コマンド1行）
```bash
# OAuth / デフォルト Streamable HTTP
gemini mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# API キー指定（-s user でユーザー全体設定へ保存）
gemini mcp add --transport http -s user kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```

#### 方法 2：`~/.gemini/settings.json` を手動編集
> **重要：** Gemini CLI の Streamable HTTP 設定キーは **`httpUrl`** です（`url` ではありません）。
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
Gemini CLI を再起動し、`/mcp` で `kusart` の接続を確認します。

</details>

<details>
<summary><strong>🐳 DeepSeek — Cherry Studio・Cline / Roo Code・Claude Code + DeepSeek API</strong></summary>

DeepSeek 公式 Web チャットは現在リモート MCP に直接対応していないため、MCP 対応クライアント上で DeepSeek API + Kusart API キーを組み合わせて利用します。

#### 方法 1：Cherry Studio / ChatWise / Open WebUI
1. モデルプロバイダーに **DeepSeek**（`deepseek-chat` / `deepseek-reasoner`）を設定します。
2. **Settings → MCP Servers → Add Server** を開きます。
3. 種別を `Streamable HTTP`、URL を `https://api.kusa.pics/api/go/mcp` に設定し、ヘッダーを追加：
   ```text
   X-API-Key: YOUR_KUSART_API_KEY
   ```

#### 方法 2：Cline / Roo Code（DeepSeek プロバイダー利用時）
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

#### 方法 3：DeepSeek の Anthropic 互換エンドポイント経由で Claude Code を使う
```bash
export ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
export ANTHROPIC_AUTH_TOKEN="${DEEPSEEK_API_KEY}"
export ANTHROPIC_MODEL="deepseek-chat"

claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```

</details>

<details>
<summary><strong>⚫ Grok (xAI) — xAI Responses API ネイティブ Remote MCP・各種クライアント</strong></summary>

#### 方法 1：xAI API ネイティブ Remote MCP Tool
```json
{
  "model": "grok-4",
  "input": "Kusart MCP を使って kusa-anima の画風一覧を表示して。",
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

#### 方法 2：Cursor / Cline / Cherry Studio で Grok を使用
プロバイダーに Grok を選び、Streamable HTTP サーバーを登録します：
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

`~/.cursor/mcp.json` またはプロジェクトの `.cursor/mcp.json` に追加：

```json
{
  "mcpServers": {
    "kusart": {
      "url": "https://api.kusa.pics/api/go/mcp"
    }
  }
}
```
初回呼び出し時にブラウザで OAuth 2.1 サインインが開きます。API キー認証にする場合は `"headers": { "X-API-Key": "YOUR_KUSART_API_KEY" }` を追加してください。

</details>

<details>
<summary><strong>💻 VS Code (GitHub Copilot)・Windsurf</strong></summary>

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
<summary><strong>🔌 汎用・stdio 専用 MCP クライアント（<code>mcp-remote</code> 経由）</strong></summary>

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
*（`--header` を外すと `mcp-remote` 経由で OAuth 2.1 ログインが起動します。）*

</details>

---

## 4. 使い方：ワークフローと組み込みプロンプト

### 5つの組み込みスラッシュプロンプト（`prompts/list`）

Claude / Cursor / Codex などプロンプト対応クライアントから、5つの定番ワークフロー（`anime_character_sheet`、`chibi_sticker_pack`、`outfit_swap`、`illust_to_video`、`character_poster`）をワンクリックで起動できます。すべて事前見積もり（`prepare_task`）と確認後に実行されます。

```text
自然言語でリクエスト（または組み込みプロンプトを選択）
  └─▶ list_my_characters / pick_style / create_upload_link （無料・OC選択・画風・直接アップロード）
        └─▶ prepare_task                                   （無料・パラメータ補完＆正確な見積もり）
              └─▶ 見積もりを承認
                    └─▶ create_task                        （クレジット消費・SSE 進捗配信）
                          └─▶ get_task(wait_seconds=30..60)（サーバー待機 + SSE 進捗 → 高解像度 URL）
```

### すぐに試せるプロンプト例

1. **画風ギャラリーから選んで生成：** *「Kusa-Anima で柔らかい水彩風ギャラリーを開いて、雨の夜に提灯を持つ銀髪の巫女を見積もりしてから生成して。」*
2. **複数モデルを並べて比較：** *「サイバーパンク猫耳カフェのポスターに合う Kusart モデルを3つ並べて試作比較して。まず合計クレジットを教えて。」*
3. **キャラ画像からダンス動画生成：** *「最近の Kusart 作品からキャラ画像を選び、ダンステンプレートを見せて 1080p のダンス動画を作って。」*
4. **OC 衣装変更・スタンプ・4倍拡大：** *「このキャラ画像を OC Editor で冬コートに着せ替え、Emoji Workshop で可愛いスタンプ3種を作り、メイン画像を4倍拡大して。」*
5. **残高と OAuth 上限の確認：** *「Kusart のクレジット残高と本日の OAuth 利用上限を確認して。」*

---

## 5. 全23ツールリファレンス

全23ツール（[`tools.json`](https://api.kusa.pics/api/go/mcp/tools.json)）に MCP 標準 `annotations`（`readOnlyHint` / `destructiveHint` / `idempotentHint` / `openWorldHint`）を完備しています。

### 5.1 探索・見積もり・残高（読み取り専用・無料）

| ツール名 | 内容 | 認証 |
| --- | --- | --- |
| `list_models` | 有効な画像・動画モデル一覧（slug・概要・開始価格） | OAuth / API Key |
| `get_model` | 単一モデルの全パラメータスキーマ・バージョン・注意点・例 | OAuth / API Key |
| `list_styles` | `kusa-anima` / `kusa-xl` / `kusa-easy` / `kusa-niji` の画風検索 | OAuth / API Key |
| `prepare_task` | 無料プリフライト：モデル推薦・前回設定読込・正確な見積もり | OAuth / API Key |
| `get_balance` | クレジット残高および OAuth 日次・1回上限を確認 | OAuth / API Key |

### 5.2 視覚ピッカー・プロンプト支援

| ツール名 | 内容 | 認証・料金 |
| --- | --- | --- |
| `pick_style` | クリック可能な画風ギャラリー（または番号付きプレビュー） | OAuth / API Key・無料 |
| `pick_lora` | 自分の LoRA（OAuth）および注目の `kusa-anima` LoRA を選択 | OAuth / API Key・無料 |
| `pick_template` | `kusa-video` / `kusa-motion` / `kusa-flash` / `image-pro` 用テンプレート選択 | OAuth / API Key・無料 |
| `pick_dance_template` | 動画プレビュー付き `kusa-dance` テンプレート選択 | OAuth / API Key・無料 |
| `pick_my_image` | 自分の最近の Kusart 作品から参照・編集・拡大用画像を選択 | **OAuth 専用**・無料 |
| `list_my_characters` | 保存済み Kusart キャラクター/OC の外見タグと参照画像 URL を取得 | **OAuth 専用**・無料 |
| `pick_inpaint_area` | 部分再描画箇所を塗るインタラクティブブラシキャンバス | OAuth / API Key・無料 |
| `enhance_prompt` | 短いアイデアを詳細な Danbooru タグ形式プロンプトに拡張 | OAuth（無料）/ API Key（1クレジット） |

### 5.3 生成・比較・素材アップロード

| ツール名 | 内容 | 認証・料金 |
| --- | --- | --- |
| `create_task` | 確認済みパラメータで画像・編集・スタンプ・拡大・動画タスクを作成 | OAuth / API Key・有料 |
| `compare_models` | 同一プロンプトを2〜4モデルの最安設定で並列比較（事前見積もり必須） | OAuth / API Key・有料 |
| `create_upload_link` | **ローカル/大容量ファイル推奨：** 15分限りの直接 HTTP アップロード URL を発行（画像 ≤10 MB・音声 ≤20 MB・動画 ≤50 MB、Base64 不要） | OAuth / API Key・無料 |
| `check_upload` | `create_upload_link` のアップロード状態を確認し公開 HTTPS URL を取得（`wait_seconds` 対応） | OAuth / API Key・読み取り専用・無料 |
| `upload_image` | 小容量ローカル画像用 Base64 / Data URI アップロード（JPG/PNG/WebP/GIF、最大10MB） | OAuth / API Key・無料 |
| `upload_media` | 小容量ローカル参照動画（MP4/MOV）・音声用 Base64 アップロード（最大10MB） | OAuth / API Key・無料 |

### 5.4 タスク管理

| ツール名 | 内容 | アノテーション |
| --- | --- | --- |
| `get_task` | 進捗確認、高解像度 URL 取得、次のステップ提案（`wait_seconds` 対応：SSE 最大60秒 / JSON 最大45秒） | 読み取り専用・無料 |
| `cancel_task` | 待機中または実行中のタスクをキャンセル | 破壊的・冪等 |

### 5.5 透かし・公開・コピー保護の設定

アカウント単位の設定で、Kusart のサイトと同じ設定が使われます。

| ツール名 | 説明 | 認証・費用 |
| --- | --- | --- |
| `get_my_settings` | これから作る作品に Kusart の透かしが入るか、公開されるか、コピー保護がかかるかと、アカウントで変更できる項目を確認（会員またはクレジットパック残高で透かし解除・非公開可） | OAuth / API キー・読み取り専用・無料 |
| `update_my_settings` | `watermark`・`public`・`copy_protection` の既定設定を一括保存（旧ツール名 `set_watermark`・`set_visibility`・`set_copy_protection` も後方互換サポート） | OAuth / API キー・無料 |

---

## 6. ディスカバリーエンドポイントと関連リンク

| リソース | URL |
| --- | --- |
| **MCP Streamable HTTP エンドポイント** | `https://api.kusa.pics/api/go/mcp` |
| **インタラクティブ設定ガイド** | [https://kusart.com/ja/mcp](https://kusart.com/ja/mcp) · [English](https://kusart.com/mcp) |
| **SEP-2127 サーバーカード（両ドメイン）** | `https://kusart.com/.well-known/mcp.json` · `https://api.kusa.pics/.well-known/mcp.json` |
| **OAuth 2.1 Protected Resource (RFC 9728)** | `https://api.kusa.pics/.well-known/oauth-protected-resource/api/go/mcp` |
| **OAuth 2.1 Authorization Server (RFC 8414)** | `https://api.kusa.pics/.well-known/oauth-authorization-server` |
| **LLMs インデックス（llms.txt）** | [https://kusart.com/llms.txt](https://kusart.com/llms.txt) |
| **API キー管理** | [https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys) |
| **OAuth 連携アプリ・利用上限** | [https://kusart.com/account/connected-apps](https://kusart.com/account/connected-apps) |
| **Kusart Agent Skills (REST CLI)** | [Kazama-Inc/kusart-skills](https://github.com/Kazama-Inc/kusart-skills) |

---

## 7. セキュリティ・上限設定・よくある質問

- **AI が意図せずクレジットを大量消費しませんか？** `prepare_task` と `compare_models`（初回）は必ず実行前に見積もりを返します。OAuth 2.1 では1回・1日の消費上限を設定でき、[kusart.com/account/connected-apps](https://kusart.com/account/connected-apps) からいつでも変更・解除可能です。
- **OAuth 2.1 の権限範囲は？** `tasks:create`、`tasks:read`、`billing:read` の最小3スコープのみです。パスワード変更や他の認可設定にはアクセスできません。
- **ファイルアップロード上限は？** ローカルファイルは **`create_upload_link` + `check_upload`** を推奨（画像 ≤10 MB・音声 ≤20 MB・動画 ≤50 MB、Base64 によるトークン消費なし）。公開 HTTPS URL はそのまま渡せます。`upload_image` / `upload_media`（Base64 最大 10 MB）もフォールバックとして利用可能です。
- **お問い合わせ：** [kusart.com/api-for-business](https://kusart.com/api-for-business) · `support@kusart.com` · [利用規約](https://kusart.com/terms) · [プライバシーポリシー](https://kusart.com/privacy)
- **作品に透かしは入りますか？公開されますか？**
  MCP で作った作品には既定で Kusart の透かしが入り、OAuth でサインインした場合は既定で公開されます（Kusart のコミュニティに表示されることがあります）。どちらも Kusart アカウントの設定に従い、サイトと同じ設定が使われます。会員およびクレジットパック残高のあるアカウントは、`set_watermark` / `set_visibility` または kusart.com のアカウントページで透かしを外したり非公開にしたりできます。コピー保護（`set_copy_protection`）は全アカウントで利用可能です。実際に適用される内容は `get_my_settings` で確認でき、`create_task` の結果にも `applied_settings` が入ります。API キーで接続した場合は、`is_public` と `copy_protection` はリクエストで指定した値のみ適用されます。MCP を通さず REST API を直接呼ぶ場合は、`watermark: true` を送らない限り透かしは入りません。

## ライセンス

[MIT](../LICENSE)
