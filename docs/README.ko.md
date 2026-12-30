<div align="center">

# Kusart MCP Server

**[Kusart](https://kusart.com) 공식 원격 Model Context Protocol(MCP) 서버**

로컬 GPU나 모델 설치 없이 **Claude**, **ChatGPT / Codex**, **Gemini**, **DeepSeek**, **Grok**, **Cursor**, **VS Code**, **Windsurf**, **Cline**, **OpenClaw**에서 바로 애니메이션 일러스트, 오리지널 캐릭터(OC), 이모티콘 스티커, 부분 수정(인페인트), 4배 업스케일, AI 애니메이션 영상을 생성하세요.

[![Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20SSE-6366f1)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/MCP%20Tools-23%20Annotated-10b981)](#5-전체-도구-레퍼런스-23개)
[![Prompts](https://img.shields.io/badge/MCP%20Prompts-5%20Built--in-8b5cf6)](#4-사용법-워크플로우-및-내장-프롬프트)
[![Models](https://img.shields.io/badge/Live%20Models-17%20Image%20%26%20Video-f59e0b)](#1-핵심-기능-및-모델-매트릭스)
[![Free Credits](https://img.shields.io/badge/Free%20Credits-200%20Welcome%20%2B%20100%2Fday-ec4899)](#2-인증-방식-및-api-키-발급-가이드)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%7C%20API%20Key-0ea5e9)](#2-인증-방식-및-api-키-발급-가이드)
[![License](https://img.shields.io/badge/License-MIT-64748b)](../LICENSE)

[![Install in Cursor](https://img.shields.io/badge/Cursor-Install%20MCP-000000?logo=cursor)](https://cursor.com/en/install-mcp?name=kusart&config=eyJ1cmwiOiJodHRwczovL2FwaS5rdXNhLnBpY3MvYXBpL2dvL21jcCJ9) [![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20MCP-0098FF?logo=visualstudiocode)](https://insiders.vscode.dev/redirect/mcp/install?name=kusart&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.kusa.pics%2Fapi%2Fgo%2Fmcp%22%7D) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.kusart%2Fanime-6366f1)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.kusart) [![Glama](https://img.shields.io/badge/Glama-Listed-14b8a6)](https://glama.ai/mcp/servers/kazama-inc/kusart-mcp-server)

[English](../README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **한국어** · [Français](README.fr.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md)

</div>

---

> **원격 MCP 엔드포인트 (Streamable HTTP + SSE):** `https://api.kusa.pics/api/go/mcp`
>
> **무료 시작:** 첫 OAuth 2.1 로그인 시 **200 웰컴 크레딧** + **매일 100 무료 크레딧** 자동 지급 (카드 등록 불필요, 이미지 8~10크레딧부터).
>
> **8개 언어 인터랙티브 설정 가이드:** **[kusart.com/ko/mcp](https://kusart.com/ko/mcp)** · [English](https://kusart.com/mcp) · [日本語](https://kusart.com/ja/mcp) · [繁體中文](https://kusart.com/zh-TW/mcp)

## 목차

1. [핵심 기능 및 모델 매트릭스](#1-핵심-기능-및-모델-매트릭스)
2. [인증 방식 및 API 키 발급 가이드](#2-인증-방식-및-api-키-발급-가이드)
3. [AI 모델·클라이언트별 빠른 연결 (클릭하여 펼치기)](#3-ai-모델클라이언트별-빠른-연결-클릭하여-펼치기)
4. [사용법: 워크플로우 및 내장 프롬프트](#4-사용법-워크플로우-및-내장-프롬프트)
5. [전체 도구 레퍼런스 (23개)](#5-전체-도구-레퍼런스-23개)
6. [자동 탐색 엔드포인트 및 생태계](#6-자동-탐색-엔드포인트-및-생태계)
7. [보안, 지출 한도 및 FAQ](#7-보안-지출-한도-및-faq)

---

## 1. 핵심 기능 및 모델 매트릭스

Kusart MCP는 단순한 이미지 생성 래퍼가 아닌, 완성형 애니메이션·일러스트 제작 파이프라인을 제공합니다.

- **애니메이션·일러스트 생성 (9개 모델):** 수백 종의 화풍(`Kusa-Anima` 303종, `Kusa-XL` 159종), 개인/추천 캐릭터 LoRA, 고미학 일러스트(`Niji Journey v7`), 가중치 화풍 블렌딩(`Kusa-Easy`), 회화풍 일러스트(`Kusa-Krea2`), 선명한 포스터·UI 타이포그래피(`GPT Image`), 고속·플래그십 편집(`Nano Banana` / `Nano Banana Pro` / `Kusa-Mix`).
- **AI 영상 및 캐릭터 애니메이션 (4개 모델):** 오디오가 포함된 유려한 애니메이션 영상(`Seedance 2.0`, `MiniMax H3`), 720p/1080p 댄스·모션 템플릿(`Kusa-Dance`), 첫 프레임/마지막 프레임 제어(`Kusa-Unlimited`).
- **캐릭터 편집, 스티커, 인페인트 및 4× 업스케일 (4개 모델):** 캐릭터 정체성을 유지하며 의상·포즈·배경·표정 변경(`OC Editor`), 캐릭터 이미지 + 이모지 1~3개로 스티커 제작(`Emoji Workshop`), 브러시 마스크 부분 재그리기(`Inpaint`), 인쇄용 최대 4배 고해상도 업스케일(`Upscale`).
- **채팅 내 인터랙티브 시각 피커:** UI 지원 호스트에서는 클릭 가능한 화풍 갤러리, LoRA 피커, 영상/댄스 템플릿, 내 작품 보관함, 인페인트 브러시 캔버스, 다중 모델 나란히 비교가 채팅창에 바로 표시됩니다. 텍스트 전용 클라이언트는 번호가 매겨진 미리보기 시트를 자동 수신합니다.
- **선견적 후결제:** 모든 유료 작업 전 무료 `prepare_task`가 파라미터를 정리하고 정확한 크레딧 견적을 보여준 뒤 사용자 확인 후에만 `create_task`로 과금합니다.

### 라이브 모델 카탈로그 (17개 모델)

실시간 버전, 스키마, 크레딧 단가는 `list_models` 도구 또는 [kusart.com/api-for-business/models](https://kusart.com/api-for-business/models)에서 확인하세요.

| 분류 | 모델 | Slug | 주요 특징 |
| --- | --- | --- | --- |
| **이미지** | Kusa-Anima | `kusa-anima` | 애니메이션 일러스트 주력, 303종 화풍, 개인/추천 캐릭터 LoRA |
| **이미지** | Kusa-XL | `kusa-xl` | 클래식 애니메이션 일러스트, 159종 화풍, img2img |
| **이미지** | Niji Journey v7 | `kusa-niji` | 고미학 일러스트, 1회 4장 생성, 스타일 레퍼런스 |
| **이미지** | Kusa-Mix | `kusa-mix` | 범용 이미지 생성 및 편집 |
| **이미지** | GPT Image | `gpt-image` | **GPT Image 2.6**(`gpt-image-2.6-flare` / `gpt-image-2.6-sunburst`) 포함, 정교한 일러스트와 포스터·캐릭터 카드·UI용 선명한 텍스트 렌더링 |
| **이미지** | Kusa-Easy | `kusa-easy` | 가중치 스타일 블렌딩, 수작업 느낌, 자연어 프롬프트 |
| **이미지** | Kusa-Krea2 | `kusa-krea2` | 자연어 기반의 부드러운 회화풍 일러스트 |
| **이미지** | Nano Banana | `kusa-flash` | 빠른 생성·편집 및 캐릭터 굿즈 스타일 변환 |
| **이미지** | Nano Banana Pro | `image-pro` | 고정밀 플래그십 이미지 생성 및 복합 편집 |
| **영상** | Seedance 2.0 | `kusa-video` | 이미지·영상·오디오 레퍼런스 기반 영상 및 오디오 출력 |
| **영상** | MiniMax H3 | `kusa-motion` | 오디오가 포함된 풍부한 캐릭터 모션 영상 |
| **영상** | Kusa-Dance | `kusa-dance` | 캐릭터 댄스·모션 전이 (720p / 1080p, OAuth 및 API Key 지원) |
| **영상** | Kusa-Unlimited | `kusa-unlimited` | 시작/끝 프레임 제어가 가능한 특화 img2vid |
| **편집/도구** | OC Editor | `oc-editor` | 캐릭터 일관성을 유지하며 의상·포즈·배경·표정 편집 |
| **편집/도구** | Emoji Workshop | `emoji-workshop` | 캐릭터 이미지 + 이모지 1~3개로 표정 스티커 제작 |
| **편집/도구** | Inpaint | `inpaint` | `pick_inpaint_area` 브러시 마스크로 지정 영역만 재그리기 |
| **편집/도구** | Upscale | `upscale` | 인쇄·배경화면용 최대 4배 고해상도 업스케일 |

---

## 2. 인증 방식 및 API 키 발급 가이드

| 항목 | 방식 A: OAuth 2.1 로그인 (개인 추천) | 방식 B: Kusart API 키 (`X-API-Key` 헤더) |
| --- | --- | --- |
| **연결 방법** | URL 입력 → 브라우저 원클릭 로그인 (PKCE + DCR) | HTTP 헤더 `X-API-Key: <API_KEY>` 전송 |
| **추천 환경** | Claude, Cursor, Codex, Gemini CLI | Grok API, DeepSeek 클라이언트, 자동화 스크립트, CI |
| **과금 기준** | 개인 계정/멤버십 요금 | 표준 API 요금 (전용 할당량 풀 또는 개인 크레딧 차감) |
| **한도 관리** | [연결된 앱](https://kusart.com/account/connected-apps)에서 건당/일일 한도 설정 및 즉시 해제 | [API 키 콘솔](https://kusart.com/api-for-business/keys)에서 발급·비활성화·교체 |
| **개인 기능** | `pick_my_image`, 개인 LoRA, 무료 `enhance_prompt`, 전체 17개 모델 지원 | `kusa-dance` 포함 전체 17개 모델/공개 LoRA 지원 (`enhance_prompt` 1크레딧, `pick_my_image`와 개인 LoRA는 OAuth 전용) |

### Kusart API 키 발급 방법 (5단계)

1. **Kusart 로그인:** [https://kusart.com](https://kusart.com)에서 로그인하거나 무료 계정을 생성합니다.
2. **API 키 콘솔 열기:** **[https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys)**로 이동합니다.
3. **새 키 생성:** **Create API Key**를 클릭하고 이름(예: `mcp-gemini`, `mcp-deepseek`)을 입력한 뒤 생성합니다.
4. **즉시 복사 및 저장:** 보안을 위해 전체 키는 생성 시 **딱 한 번**만 표시됩니다. 바로 복사해 환경 변수에 저장하세요:
   ```bash
   export KUSART_API_KEY="your_api_key_here"
   ```
5. **`X-API-Key` 헤더로 전달:** 클라이언트 또는 API 요청에 `X-API-Key: <API_KEY>`를 넣습니다 (`Authorization: Bearer`가 아님). 잔액은 `get_balance`로 언제든 확인할 수 있습니다.

> **보안 주의:** API 키를 공개 저장소에 커밋하거나 스크린샷에 노출하지 마세요.

---

## 3. AI 모델·클라이언트별 빠른 연결 (클릭하여 펼치기)

아래에서 원하는 클라이언트를 클릭하면 복사 가능한 설정이 펼쳐집니다. *(GitHub Markdown은 JS 탭을 실행하지 않으므로 접이식 패널을 사용합니다. 실제 인터랙티브 탭은 [kusart.com/mcp](https://kusart.com/mcp)에서 이용하세요.)*

| AI 모델 / 클라이언트 | 전송 방식 | 권장 인증 | 보기 |
| --- | --- | --- | --- |
| **Claude** (Web / Desktop / Claude Code) | 네이티브 Streamable HTTP | OAuth 2.1 또는 `X-API-Key` | 아래 펼치기 |
| **ChatGPT & OpenAI Codex** | Streamable HTTP / Responses API | OAuth 2.1 또는 `X-API-Key` | 아래 펼치기 |
| **Gemini** (Gemini CLI / Google MCP) | Streamable HTTP (`httpUrl`) | OAuth 2.1 또는 `X-API-Key` | 아래 펼치기 |
| **DeepSeek** (Cherry Studio / Cline / Claude Code) | MCP 클라이언트 경유 HTTP | `X-API-Key` | 아래 펼치기 |
| **Grok (xAI)** (xAI Responses API / 클라이언트) | 네이티브 원격 MCP (`type: "mcp"`) | `X-API-Key` | 아래 펼치기 |
| **Cursor** | 네이티브 Streamable HTTP | OAuth 2.1 또는 `X-API-Key` | 아래 펼치기 |
| **VS Code (Copilot) & Windsurf** | 네이티브 Streamable HTTP | OAuth 2.1 또는 `X-API-Key` | 아래 펼치기 |
| **stdio 전용 MCP 클라이언트** | `mcp-remote` 브리지 | `X-API-Key` 또는 OAuth | 아래 펼치기 |

<details open>
<summary><strong>🟣 Claude — Claude Web, Desktop & Claude Code</strong></summary>

#### 방법 1: Claude Code CLI
```bash
# OAuth 2.1 로그인 (권장, API 키 불필요)
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# 또는 API 키 사용
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```
Claude Code에서 `/mcp`를 입력해 연결 상태를 확인하세요.

#### 방법 2: Claude Web & Desktop
1. **Settings → Connectors → Add custom connector**를 엽니다.
2. 서버 URL에 `https://api.kusa.pics/api/go/mcp`를 붙여넣습니다.
3. OAuth 2.1로 Kusart 계정에 로그인합니다.

</details>

<details>
<summary><strong>🟢 ChatGPT & OpenAI Codex</strong></summary>

#### 방법 1: OpenAI Codex CLI
```bash
codex mcp add kusart --url https://api.kusa.pics/api/go/mcp
```
API 키 사용 시 `~/.codex/config.toml`:
```toml
[mcp_servers.kusart]
url = "https://api.kusa.pics/api/go/mcp"
http_headers = { "X-API-Key" = "YOUR_KUSART_API_KEY" }
```

#### 방법 2: ChatGPT Web (Connectors / Apps)
1. **Settings → Apps & Connectors → Create / Add MCP Server**를 엽니다.
2. `https://api.kusa.pics/api/go/mcp`를 입력하고 OAuth 2.1로 로그인합니다.

#### 방법 3: OpenAI Responses API (Remote MCP Tool)
```json
{
  "model": "gpt-5",
  "input": "Kusart 애니메이션 모델 목록을 보여주고 Kusa-Anima 1:1 일러스트 견적을 알려줘.",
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
<summary><strong>🔵 Gemini — Gemini CLI & Google MCP 클라이언트</strong></summary>

#### 방법 1: Gemini CLI
```bash
# OAuth / 기본 Streamable HTTP
gemini mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# API 키 사용 (-s user로 전역 저장)
gemini mcp add --transport http -s user kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```

#### 방법 2: `~/.gemini/settings.json` 직접 편집
> **중요:** Gemini CLI의 Streamable HTTP 필드는 `url`이 아니라 **`httpUrl`**입니다.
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
Gemini CLI를 재시작한 뒤 `/mcp`로 연결을 확인하세요.

</details>

<details>
<summary><strong>🐳 DeepSeek — Cherry Studio, Cline / Roo Code & Claude Code + DeepSeek API</strong></summary>

DeepSeek 웹 채팅은 아직 원격 MCP를 기본 지원하지 않으므로 MCP 지원 클라이언트에 DeepSeek API + Kusart API 키를 연결해 사용합니다.

#### 방법 1: Cherry Studio / ChatWise / Open WebUI
1. 모델 공급자로 **DeepSeek**(`deepseek-chat` 또는 `deepseek-reasoner`)을 선택합니다.
2. **Settings → MCP Servers → Add Server**로 이동합니다.
3. 유형은 `Streamable HTTP`, URL은 `https://api.kusa.pics/api/go/mcp`, 헤더에 아래 값을 추가합니다:
   ```text
   X-API-Key: YOUR_KUSART_API_KEY
   ```

#### 방법 2: Cline / Roo Code (VS Code + DeepSeek)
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

#### 방법 3: DeepSeek Anthropic 호환 엔드포인트로 Claude Code 실행
```bash
export ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
export ANTHROPIC_AUTH_TOKEN="${DEEPSEEK_API_KEY}"
export ANTHROPIC_MODEL="deepseek-chat"

claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```

</details>

<details>
<summary><strong>⚫ Grok (xAI) — xAI Responses API 네이티브 원격 MCP 및 클라이언트</strong></summary>

#### 방법 1: xAI API 네이티브 Remote MCP Tool
```json
{
  "model": "grok-4",
  "input": "Kusart MCP로 kusa-anima에서 사용할 수 있는 화풍을 조회해줘.",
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

#### 방법 2: Cursor / Cline / Cherry Studio에서 Grok 사용
LLM 공급자를 Grok으로 선택하고 아래 Streamable HTTP 서버를 추가합니다:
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

`~/.cursor/mcp.json` 또는 프로젝트의 `.cursor/mcp.json`에 추가:
```json
{
  "mcpServers": {
    "kusart": {
      "url": "https://api.kusa.pics/api/go/mcp"
    }
  }
}
```
첫 도구 호출 시 브라우저 OAuth 2.1 로그인이 열립니다. API 키 방식은 `"headers": { "X-API-Key": "YOUR_KUSART_API_KEY" }`를 추가하세요.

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
<summary><strong>🔌 일반 / stdio 전용 MCP 클라이언트 (<code>mcp-remote</code>)</strong></summary>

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
*(`--header` 옵션을 빼면 `mcp-remote`가 OAuth 2.1 브라우저 로그인을 실행합니다.)*

</details>

---

## 4. 사용법: 워크플로우 및 내장 프롬프트

### 5가지 내장 슬래시 프롬프트 (`prompts/list`)

Claude, Cursor, Codex 등 MCP 프롬프트 지원 클라이언트에서 5가지 크리에이티브 워크플로우(`anime_character_sheet`, `chibi_sticker_pack`, `outfit_swap`, `illust_to_video`, `character_poster`)를 바로 실행할 수 있습니다.

```text
자연어 요청 (또는 내장 슬래시 프롬프트)
  └─▶ list_my_characters / pick_style / create_upload_link (무료 · OC·화풍 선택 / 직접 파일 업로드)
        └─▶ prepare_task                                   (무료 · 파라미터 확정 및 정확한 견적)
              └─▶ 사용자 승인
                    └─▶ create_task                        (크레딧 차감 · SSE 실시간 진행률)
                          └─▶ get_task(wait_seconds=30..60)(서버 대기 + SSE 진행률 → 고해상도 URL)
```

### 바로 써볼 수 있는 프롬프트

1. **화풍 갤러리로 일러스트 생성:** *"Kusa-Anima에서 수채화풍 갤러리를 열어줘. 비 오는 밤 등불을 든 은발 무녀를 견적 낸 뒤 확인하면 생성해줘."*
2. **다중 모델 나란히 비교:** *"사이버펑크 고양이 카페 포스터에 어울리는 Kusart 모델 3개를 나란히 비교해줘. 먼저 총 크레딧부터 알려줘."*
3. **캐릭터 댄스 영상:** *"최근 Kusart 내 작품에서 캐릭터 이미지를 고르고, 댄스 템플릿을 보여준 뒤 1080p 댄스 영상으로 만들어줘."*
4. **OC 의상 변경·스티커·4배 확대:** *"이 캐릭터 이미지를 OC Editor로 겨울 코트 의상으로 바꾸고, Emoji Workshop으로 귀여운 스티커 3장을 만든 뒤 메인 이미지를 4배 업스케일해줘."*
5. **잔액 및 OAuth 한도 조회:** *"내 Kusart 크레딧 잔액과 오늘 OAuth 사용 한도를 확인해줘."*

---

## 5. 전체 도구 레퍼런스 (23개)

모든 23개 도구([`tools.json`](https://api.kusa.pics/api/go/mcp/tools.json))에는 표준 MCP `annotations`(`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`)가 선언되어 있습니다.

### 5.1 탐색·견적·잔액 (읽기 전용 · 무료)

| 도구명 | 설명 | 인증 |
| --- | --- | --- |
| `list_models` | 활성 이미지·영상 모델 목록, slug, 요약, 시작 가격 조회 | OAuth / API Key |
| `get_model` | 단일 모델의 전체 파라미터 스키마, 버전, 유의사항, 예시 조회 | OAuth / API Key |
| `list_styles` | `kusa-anima` / `kusa-xl` / `kusa-easy` / `kusa-niji` 프리셋 화풍 검색 | OAuth / API Key |
| `prepare_task` | 무료 사전 점검: 모델 추천, 이전 OAuth 설정 불러오기, 정확한 견적 계산 | OAuth / API Key |
| `get_balance` | 잔여 크레딧 및 OAuth 일일/건당 한도 조회 | OAuth / API Key |

### 5.2 시각 피커 및 프롬프트 도우미

| 도구명 | 설명 | 인증 및 비용 |
| --- | --- | --- |
| `pick_style` | 클릭형 화풍 갤러리 (또는 번호 미리보기 시트) | OAuth / API Key · 무료 |
| `pick_lora` | 개인 LoRA(OAuth) 및 추천 `kusa-anima` LoRA 선택 (트리거 워드 자동 추가) | OAuth / API Key · 무료 |
| `pick_template` | `kusa-video` / `kusa-motion` / `kusa-flash` / `image-pro` 템플릿 선택 | OAuth / API Key · 무료 |
| `pick_dance_template` | 영상 미리보기가 포함된 `kusa-dance` 댄스 템플릿 탐색 | OAuth / API Key · 무료 |
| `pick_my_image` | 최근 Kusart 내 작품에서 참조/편집/스티커/업스케일용 이미지 선택 | **OAuth 전용** · 무료 |
| `list_my_characters` | 저장된 Kusart 캐릭터/OC의 외형 태그와 참조 이미지 URL 조회 | **OAuth 전용** · 무료 |
| `pick_inpaint_area` | 부분 재그리기 영역을 칠하는 브러시 캔버스 | OAuth / API Key · 무료 |
| `enhance_prompt` | 짧은 아이디어를 Danbooru 태그 프롬프트로 확장 | OAuth(무료) / API Key(1크레딧) |

### 5.3 생성·비교 및 미디어 업로드

| 도구명 | 설명 | 인증 및 비용 |
| --- | --- | --- |
| `create_task` | 확정된 파라미터로 이미지·편집·스티커·업스케일·영상 작업 생성 | OAuth / API Key · 유료 |
| `compare_models` | 동일 프롬프트로 2~4개 모델 최저가 나란히 비교 (사전 견적 필수) | OAuth / API Key · 유료 |
| `create_upload_link` | **로컬/대용량 파일 권장:** 15분 1회용 직접 HTTP 멀티파트 업로드 URL 발급 (이미지 ≤10MB, 오디오 ≤20MB, 영상 ≤50MB, Base64 불필요) | OAuth / API Key · 무료 |
| `check_upload` | `create_upload_link` 업로드 상태 확인 및 공개 HTTPS URL 반환 (`wait_seconds` 지원) | OAuth / API Key · 읽기 전용 · 무료 |
| `upload_image` | 소용량 로컬 이미지 Base64/Data URI 업로드 (JPG/PNG/WebP/GIF, 최대 10MB) | OAuth / API Key · 무료 |
| `upload_media` | 소용량 로컬 참조 영상/오디오 Base64 업로드 (최대 10MB) | OAuth / API Key · 무료 |

### 5.4 작업 상태 관리

| 도구명 | 설명 | 어노테이션 |
| --- | --- | --- |
| `get_task` | 진행 상태 조회, 고해상도 이미지/영상 URL 반환 (`wait_seconds` 지원: SSE 최대 60초 / JSON 최대 45초) | 읽기 전용 · 무료 |
| `cancel_task` | 대기 중이거나 실행 중인 작업 취소 | 파괴적 · 멱등 |

### 5.5 워터마크, 공개 및 복사 방지 설정

계정 단위 설정이며 Kusart 웹사이트와 같은 설정을 사용합니다.

| 도구명 | 설명 | 인증 및 비용 |
| --- | --- | --- |
| `get_my_settings` | 앞으로 만드는 결과물에 Kusart 워터마크가 들어가는지, 공개되는지, 복사 방지가 걸리는지와 계정에서 바꿀 수 있는 항목 확인 (멤버 또는 크레딧 팩 잔액 보유 시 워터마크 해제/비공개 가능) | OAuth / API Key · 읽기 전용 · 무료 |
| `update_my_settings` | `watermark`, `public`, `copy_protection` 기본 설정을 한 번에 저장 (기존 `set_watermark`, `set_visibility`, `set_copy_protection` 이름도 하위 호환 지원) | OAuth / API Key · 무료 |

---

## 6. 자동 탐색 엔드포인트 및 생태계

| 리소스 | URL |
| --- | --- |
| **MCP Streamable HTTP 엔드포인트** | `https://api.kusa.pics/api/go/mcp` |
| **인터랙티브 설정 가이드 및 모델 카탈로그** | [https://kusart.com/mcp](https://kusart.com/mcp) · [日本語](https://kusart.com/ja/mcp) |
| **SEP-2127 서버 카드 (양쪽 도메인)** | `https://kusart.com/.well-known/mcp.json` · `https://api.kusa.pics/.well-known/mcp.json` |
| **OAuth 2.1 Protected Resource (RFC 9728)** | `https://api.kusa.pics/.well-known/oauth-protected-resource/api/go/mcp` |
| **OAuth 2.1 Authorization Server (RFC 8414)** | `https://api.kusa.pics/.well-known/oauth-authorization-server` |
| **LLMs 인덱스 (llms.txt)** | [https://kusart.com/llms.txt](https://kusart.com/llms.txt) |
| **API 키 콘솔** | [https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys) |
| **OAuth 연결된 앱 및 한도** | [https://kusart.com/account/connected-apps](https://kusart.com/account/connected-apps) |
| **Kusart Agent Skills (REST CLI)** | [Kazama-Inc/kusart-skills](https://github.com/Kazama-Inc/kusart-skills) |

---

## 7. 보안, 지출 한도 및 FAQ

- **AI가 실수로 크레딧을 모두 써버릴 위험은 없나요?** `prepare_task`와 `compare_models`는 실행 전 정확한 견적을 먼저 제시합니다. OAuth 2.1 로그인 시 건당·일일 한도를 직접 걸고 [kusart.com/account/connected-apps](https://kusart.com/account/connected-apps)에서 언제든 수정·해제할 수 있습니다.
- **OAuth 2.1이 요청하는 권한은?** `tasks:create`, `tasks:read`, `billing:read` 3가지 최소 권한만 요청합니다.
- **파일 업로드 제한은?** 로컬 파일은 **`create_upload_link` + `check_upload`** 사용을 권장합니다 (이미지 ≤10 MB, 오디오 ≤20 MB, 영상 ≤50 MB, Base64 컨텍스트 낭비 없음). 공개 HTTPS URL은 바로 전달할 수 있으며 `upload_image` / `upload_media`(최대 10 MB Base64)도 폴백으로 지원합니다.
- **문의:** [kusart.com/api-for-business](https://kusart.com/api-for-business) · `support@kusart.com` · [이용약관](https://kusart.com/terms) · [개인정보 처리방침](https://kusart.com/privacy)
- **결과물에 워터마크가 들어가나요? 공개되나요?**
  MCP로 만든 결과물에는 기본적으로 Kusart 워터마크가 들어가고, OAuth로 로그인한 경우 기본적으로 공개됩니다 (Kusart 커뮤니티에 표시될 수 있음). 두 항목 모두 Kusart 계정 설정을 따르며 웹사이트와 같은 설정을 사용합니다. 멤버 또는 크레딧 팩 잔액이 있는 계정은 `set_watermark` / `set_visibility` 또는 kusart.com 계정 페이지에서 워터마크를 끄거나 비공개로 설정할 수 있습니다. 복사 방지(`set_copy_protection`)는 모든 계정에서 사용할 수 있습니다. 실제로 적용될 내용은 `get_my_settings`로 확인할 수 있고 `create_task` 결과에도 `applied_settings`가 포함됩니다. API 키로 연결한 경우에는 `is_public`과 `copy_protection`이 요청 파라미터에만 따릅니다. MCP를 거치지 않고 REST API를 직접 호출하면 `watermark: true`를 보내지 않는 한 워터마크가 들어가지 않습니다.

## 라이선스

[MIT](../LICENSE)
