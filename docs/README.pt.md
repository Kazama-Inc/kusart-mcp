<div align="center">

# Kusart MCP Server

**Servidor remoto oficial Model Context Protocol (MCP) da [Kusart](https://kusart.com)**

Gere ilustrações anime, personagens originais (OCs), figurinhas, retoques localizados (inpainting), ampliações 4× e vídeos anime com IA diretamente no **Claude**, **ChatGPT / Codex**, **Gemini**, **DeepSeek**, **Grok**, **Cursor**, **VS Code**, **Windsurf**, **Cline** e **OpenClaw** — sem GPU local nem instalação de modelos.

[![Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20SSE-6366f1)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/MCP%20Tools-23%20Annotated-10b981)](#5-referência-completa-das-23-ferramentas)
[![Prompts](https://img.shields.io/badge/MCP%20Prompts-5%20Built--in-8b5cf6)](#4-como-usar-fluxo-de-trabalho-e-exemplos-de-prompts)
[![Models](https://img.shields.io/badge/Live%20Models-17%20Image%20%26%20Video-f59e0b)](#1-recursos-principais-e-catálogo-de-modelos)
[![Free Credits](https://img.shields.io/badge/Free%20Credits-200%20Welcome%20%2B%20100%2Fday-ec4899)](#2-autenticação-e-como-obter-uma-api-key)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%7C%20API%20Key-0ea5e9)](#2-autenticação-e-como-obter-uma-api-key)
[![License](https://img.shields.io/badge/License-MIT-64748b)](../LICENSE)

[![Install in Cursor](https://img.shields.io/badge/Cursor-Install%20MCP-000000?logo=cursor)](https://cursor.com/en/install-mcp?name=kusart&config=eyJ1cmwiOiJodHRwczovL2FwaS5rdXNhLnBpY3MvYXBpL2dvL21jcCJ9) [![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20MCP-0098FF?logo=visualstudiocode)](https://insiders.vscode.dev/redirect/mcp/install?name=kusart&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.kusa.pics%2Fapi%2Fgo%2Fmcp%22%7D) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.kusart%2Fanime-6366f1)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.kusart) [![Glama](https://img.shields.io/badge/Glama-Listed-14b8a6)](https://glama.ai/mcp/servers/kazama-inc/kusart-mcp-server)

[English](../README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Español](README.es.md) · **Português** · [Deutsch](README.de.md)

</div>

---

> **Endpoint MCP remoto (Streamable HTTP + SSE):** `https://api.kusa.pics/api/go/mcp`
>
> **Comece grátis:** o primeiro login OAuth 2.1 libera automaticamente **200 créditos de boas-vindas** + **100 créditos diários** (sem cartão).
>
> **Configuração interativa (8 idiomas):** **[kusart.com/pt/mcp](https://kusart.com/pt/mcp)** · [English](https://kusart.com/mcp) · [日本語](https://kusart.com/ja/mcp)

## Sumário

1. [Recursos principais e catálogo de modelos](#1-recursos-principais-e-catálogo-de-modelos)
2. [Autenticação e como obter uma API Key](#2-autenticação-e-como-obter-uma-api-key)
3. [Conexão rápida por modelo de IA e cliente](#3-conexão-rápida-por-modelo-de-ia-e-cliente)
4. [Como usar: fluxo de trabalho e exemplos de prompts](#4-como-usar-fluxo-de-trabalho-e-exemplos-de-prompts)
5. [Referência completa das 23 ferramentas](#5-referência-completa-das-23-ferramentas)
6. [Endpoints de descoberta e ecossistema](#6-endpoints-de-descoberta-e-ecossistema)
7. [Segurança, limites de gasto e FAQ](#7-segurança-limites-de-gasto-e-faq)

---

## 1. Recursos principais e catálogo de modelos

O Kusart MCP oferece um pipeline completo de criação anime e ilustração:

- **Geração anime e ilustração (9 modelos):** Centenas de estilos (`Kusa-Anima` 303 estilos, `Kusa-XL` 159 estilos), LoRAs pessoais e em destaque, alta estética (`Niji Journey v7`), mistura ponderada de estilos (`Kusa-Easy`), acabamento pictórico (`Kusa-Krea2`), texto nítido para pôsteres e UI (`GPT Image`) e edição rápida/topo de linha (`Nano Banana` / `Nano Banana Pro` / `Kusa-Mix`).
- **Vídeo IA e animação de personagens (4 modelos):** Vídeos anime com áudio (`Seedance 2.0`, `MiniMax H3`), dança e movimento em 720p/1080p (`Kusa-Dance`) e controle de primeiro e último quadro (`Kusa-Unlimited`).
- **Edição de OC, figurinhas, inpainting e ampliação 4× (4 modelos):** Altere roupas, pose, expressão ou cenário mantendo a identidade (`OC Editor`), crie figurinhas com 1–3 emojis (`Emoji Workshop`), repinte áreas com pincel (`Inpaint`) ou amplie até 4× para impressão (`Upscale`).
- **Seletores visuais interativos no chat:** Galerias de estilos, seletor de LoRA, templates de vídeo/dança, sua galeria pessoal Kusart, pincel de máscara inpaint e comparação lado a lado.
- **Orçamento gratuito antes de gastar:** `prepare_task` resolve parâmetros e informa o custo exato antes que `create_task` cobre créditos.

### Catálogo de modelos ativos (17 modelos)

Consulte `list_models` ou [kusart.com/api-for-business/models](https://kusart.com/api-for-business/models) para versões e valores em tempo real.

| Categoria | Modelo | Slug | Destaques |
| --- | --- | --- | --- |
| **Imagem** | Kusa-Anima | `kusa-anima` | Ilustração anime, 303 estilos e LoRAs pessoais/destaque |
| **Imagem** | Kusa-XL | `kusa-xl` | Ilustração anime clássica, 159 estilos e image-to-image |
| **Imagem** | Niji Journey v7 | `kusa-niji` | Ilustrações de alta estética, 4 imagens por execução |
| **Imagem** | Kusa-Mix | `kusa-mix` | Geração e edição de imagens de uso geral |
| **Imagem** | GPT Image | `gpt-image` | Inclui **GPT Image 2.6** (`gpt-image-2.6-flare` / `gpt-image-2.6-sunburst`) para ilustrações refinadas e texto nítido em pôsteres, fichas OC e UI |
| **Imagem** | Kusa-Easy | `kusa-easy` | Mistura de estilos por peso, traço artesanal, linguagem natural |
| **Imagem** | Kusa-Krea2 | `kusa-krea2` | Ilustração suave e pictórica em linguagem natural |
| **Imagem** | Nano Banana | `kusa-flash` | Geração rápida, edição e estilos de produtos colecionáveis |
| **Imagem** | Nano Banana Pro | `image-pro` | Geração principal de alta precisão e edição avançada |
| **Vídeo** | Seedance 2.0 | `kusa-video` | Vídeo com referências de imagem, vídeo e áudio com saída sonora |
| **Vídeo** | MiniMax H3 | `kusa-motion` | Movimento expressivo de personagem com áudio sincronizado |
| **Vídeo** | Kusa-Dance | `kusa-dance` | Dança e transferência de movimento (720p / 1080p; OAuth e API Key) |
| **Vídeo** | Kusa-Unlimited | `kusa-unlimited` | Image-to-video com controle de quadro inicial e final |
| **Edição** | OC Editor | `oc-editor` | Edita roupa, pose, fundo ou expressão preservando a identidade |
| **Edição** | Emoji Workshop | `emoji-workshop` | Gera figurinhas expressivas com uma imagem OC + 1–3 emojis |
| **Edição** | Inpaint | `inpaint` | Repintura parcial com máscara de pincel (`pick_inpaint_area`) |
| **Edição** | Upscale | `upscale` | Ampliação até 4× para impressão e papéis de parede |

---

## 2. Autenticação e como obter uma API Key

| Item | Método A: Login OAuth 2.1 (Recomendado) | Método B: API Key Kusart (`X-API-Key`) |
| --- | --- | --- |
| **Configuração** | Colar URL → login no navegador (PKCE + DCR) | Enviar cabeçalho `X-API-Key: <SUA_API_KEY>` |
| **Ideal para** | Claude, Cursor, Codex, Gemini CLI | Grok API, clientes DeepSeek, scripts, CI e automação |
| **Cobrança** | Preço da sua conta / assinatura | Preço padrão da API (pool de cota ou créditos da conta) |
| **Controle de gastos** | Limites por tarefa e diários em [Connected Apps](https://kusart.com/account/connected-apps) | Crie, revogue ou rotacione chaves em [API Keys](https://kusart.com/api-for-business/keys) |
| **Recursos pessoais** | Libera `pick_my_image`, LoRAs pessoais, `enhance_prompt` grátis e todos os 17 modelos | Todos os 17 modelos incluindo `kusa-dance` e LoRAs públicos (`enhance_prompt`: 1 crédito; `pick_my_image` e LoRAs pessoais: só OAuth) |

### Como gerar sua API Key Kusart (5 passos)

1. **Entre na Kusart:** Acesse [https://kusart.com](https://kusart.com) e faça login (ou crie uma conta grátis).
2. **Abra o painel de API Keys:** Acesse **[https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys)**.
3. **Crie uma chave:** Clique em **Create API Key**, escolha um nome (ex.: `mcp-gemini`) e confirme.
4. **Copie na hora:** Por segurança, a chave completa aparece **apenas uma vez**. Salve em uma variável de ambiente:
   ```bash
   export KUSART_API_KEY="sua_api_key"
   ```
5. **Envie no cabeçalho `X-API-Key`:** Use `X-API-Key: <SUA_API_KEY>` (e não `Authorization: Bearer`). Verifique o saldo a qualquer momento com `get_balance`.

---

## 3. Conexão rápida por modelo de IA e cliente

Clique em qualquer painel abaixo para expandir a configuração pronta para copiar. *(Para abas interativas em um clique, use [kusart.com/mcp](https://kusart.com/mcp).)*

| Modelo IA / Cliente | Transporte | Autenticação recomendada | Ver |
| --- | --- | --- | --- |
| **Claude** (Web, Desktop, Claude Code) | Streamable HTTP nativo | OAuth 2.1 ou `X-API-Key` | Expandir |
| **ChatGPT & OpenAI Codex** | Streamable HTTP / Responses API | OAuth 2.1 ou `X-API-Key` | Expandir |
| **Gemini** (Gemini CLI / clientes Google MCP) | Streamable HTTP (`httpUrl`) | OAuth 2.1 ou `X-API-Key` | Expandir |
| **DeepSeek** (Cherry Studio / Cline / Claude Code) | HTTP via cliente MCP | `X-API-Key` | Expandir |
| **Grok (xAI)** (xAI Responses API / clientes) | Remote MCP nativo (`type: "mcp"`) | `X-API-Key` | Expandir |
| **Cursor** | Streamable HTTP nativo | OAuth 2.1 ou `X-API-Key` | Expandir |
| **VS Code (Copilot) & Windsurf** | Streamable HTTP nativo | OAuth 2.1 ou `X-API-Key` | Expandir |
| **Clientes MCP apenas stdio** | Ponte `mcp-remote` | `X-API-Key` ou OAuth | Expandir |

<details open>
<summary><strong>🟣 Claude — Claude Web, Desktop e Claude Code</strong></summary>

```bash
# OAuth 2.1 (recomendado, sem API key)
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# Ou com API key Kusart
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```
No **Claude Web / Desktop**: **Settings → Connectors → Add custom connector** → cole `https://api.kusa.pics/api/go/mcp`.

</details>

<details>
<summary><strong>🟢 ChatGPT e OpenAI Codex</strong></summary>

```bash
codex mcp add kusart --url https://api.kusa.pics/api/go/mcp
```
Ou em `~/.codex/config.toml`:
```toml
[mcp_servers.kusart]
url = "https://api.kusa.pics/api/go/mcp"
http_headers = { "X-API-Key" = "YOUR_KUSART_API_KEY" }
```
**OpenAI Responses API:**
```json
{
  "model": "gpt-5",
  "input": "Liste os modelos anime da Kusart e faça a cotação de uma ilustração 1:1 no Kusa-Anima.",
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
<summary><strong>🔵 Gemini — Gemini CLI e clientes MCP do Google</strong></summary>

```bash
gemini mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# Com API Key (escopo global -s user)
gemini mcp add --transport http -s user kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```
Ou em `~/.gemini/settings.json` *(importante: o Gemini CLI usa **`httpUrl`**, não `url`)*:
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

</details>

<details>
<summary><strong>🐳 DeepSeek — Cherry Studio, Cline / Roo Code e Claude Code + DeepSeek API</strong></summary>

O chat web da DeepSeek ainda não possui conector MCP remoto nativo; conecte o DeepSeek via um cliente compatível com MCP:

- **Cherry Studio / ChatWise / Open WebUI:** Selecione DeepSeek, vá em **Settings → MCP Servers → Add Server** (`Streamable HTTP`, URL `https://api.kusa.pics/api/go/mcp`, cabeçalho `X-API-Key: YOUR_KUSART_API_KEY`).
- **Cline / Roo Code:**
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
- **Claude Code com endpoint compatível Anthropic da DeepSeek:**
```bash
export ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
export ANTHROPIC_AUTH_TOKEN="${DEEPSEEK_API_KEY}"
export ANTHROPIC_MODEL="deepseek-chat"
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp --header "X-API-Key: ${KUSART_API_KEY}"
```

</details>

<details>
<summary><strong>⚫ Grok (xAI) — xAI Responses API Remote MCP e clientes</strong></summary>

```json
{
  "model": "grok-4",
  "input": "Use o Kusart MCP para listar os estilos de kusa-anima.",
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
Também funciona com Grok no Cursor / Cline / Cherry Studio usando `https://api.kusa.pics/api/go/mcp` e o cabeçalho `X-API-Key`.

</details>

<details>
<summary><strong>⚡ Cursor</strong></summary>

```json
{
  "mcpServers": {
    "kusart": {
      "url": "https://api.kusa.pics/api/go/mcp"
    }
  }
}
```
Adicione `"headers": { "X-API-Key": "YOUR_KUSART_API_KEY" }` para autenticar com API Key em vez de OAuth 2.1.

</details>

<details>
<summary><strong>💻 VS Code (GitHub Copilot) e Windsurf</strong></summary>

**VS Code (`.vscode/mcp.json`):**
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
**Windsurf (`~/.codeium/windsurf/mcp_config.json`):**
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
<summary><strong>🔌 Clientes MCP apenas stdio (via <code>mcp-remote</code>)</strong></summary>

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

</details>

---

## 4. Como usar: fluxo de trabalho e exemplos de prompts

```text
Pedido em linguagem natural
  └─▶ pick_style / pick_lora / pick_template   (Grátis · escolha visual)
        └─▶ prepare_task                       (Grátis · parâmetros e cotação exata)
              └─▶ Confirmação do usuário
                    └─▶ create_task            (Débito de créditos · imagem em ~25 s)
                          └─▶ get_task         (URLs em alta resolução + próximos passos)
```

1. **Ilustração + seletor de estilo:** *"Abra a galeria aquarela no Kusa-Anima, faça a cotação de uma sacerdotisa de cabelos prateados na chuva e gere após minha confirmação."*
2. **Comparação lado a lado:** *"Compare 3 modelos Kusart para um pôster de café cyberpunk e mostre o custo total primeiro."*
3. **Vídeo de dança 1080p:** *"Escolha meu personagem mais recente na Kusart, mostre modelos de dança e anime em 1080p."*
4. **Edição OC, figurinhas e 4×:** *"Troque a roupa para um casaco de inverno com OC Editor, crie 3 figurinhas com Emoji Workshop e amplie em 4×."*
5. **Saldo e limites:** *"Verifique meu saldo de créditos Kusart e meu limite OAuth de hoje."*

---

## 5. Referência completa das 23 ferramentas

Todas as 23 ferramentas ativas ([`tools.json`](https://api.kusa.pics/api/go/mcp/tools.json)) incluem as 4 anotações MCP padrão (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) e 5 prompts slash integrados (`anime_character_sheet`, `chibi_sticker_pack`, `outfit_swap`, `illust_to_video`, `character_poster`).

| Módulo | Ferramentas | Acesso e custo |
| --- | --- | --- |
| **Descoberta, cotação e saldo** | `list_models`, `get_model`, `list_styles`, `prepare_task`, `get_balance` | Somente leitura · Grátis (OAuth / API Key) |
| **Seletores visuais, OCs e prompts** | `pick_style`, `pick_lora`, `pick_template`, `pick_dance_template`, `pick_my_image` (**só OAuth**), `list_my_characters` (**só OAuth**), `pick_inpaint_area`, `enhance_prompt` | Grátis (`enhance_prompt`: grátis OAuth / 1 crédito API Key) |
| **Geração e mídia** | `create_task`, `compare_models`, `create_upload_link`, `check_upload`, `upload_image`, `upload_media` | Gerações com orçamento prévio; upload direto grátis (imagem ≤10 MB, áudio ≤20 MB, vídeo ≤50 MB) |
| **Controle de tarefas** | `get_task` (somente leitura, `wait_seconds` até 60 s SSE / 45 s JSON), `cancel_task` (destrutivo / idempotente) | Progresso SSE em tempo real e cancelamento |
| **Marca d'água, visibilidade e proteção** | `get_my_settings` (somente leitura), `update_my_settings` (nomes antigos `set_watermark` / `set_visibility` / `set_copy_protection` continuam compatíveis) | Grátis (OAuth / API Key); membros ou contas com pacote de créditos podem desativar a marca d'água ou criar em privado |

---

## 6. Endpoints de descoberta e ecossistema

- **Endpoint MCP:** `https://api.kusa.pics/api/go/mcp`
- **Guia interativo:** [https://kusart.com/mcp](https://kusart.com/mcp) · [日本語](https://kusart.com/ja/mcp)
- **SEP-2127 Server Card:** `https://kusart.com/.well-known/mcp.json` · `https://api.kusa.pics/.well-known/mcp.json`
- **OAuth 2.1 Discovery:** `https://api.kusa.pics/.well-known/oauth-protected-resource/api/go/mcp` · `https://api.kusa.pics/.well-known/oauth-authorization-server`
- **Índice LLMs:** [https://kusart.com/llms.txt](https://kusart.com/llms.txt)
- **Console API Keys / Apps conectados:** [kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys) · [kusart.com/account/connected-apps](https://kusart.com/account/connected-apps)
- **Kusart Agent Skills:** [Kazama-Inc/kusart-skills](https://github.com/Kazama-Inc/kusart-skills)

---

## 7. Segurança, limites de gasto e FAQ

- **Proteção de créditos:** `prepare_task` e `compare_models` cotam antes de cobrar. Com OAuth 2.1 você define tetos por tarefa e diários e revoga o acesso a qualquer momento.
- **Permissões OAuth 2.1:** apenas `tasks:create`, `tasks:read` e `billing:read`.
- **Limite de upload:** recomendamos **`create_upload_link` + `check_upload`** (upload HTTP direto sem base64: imagem ≤10 MB, áudio ≤20 MB, vídeo ≤50 MB); `upload_image` / `upload_media` (≤10 MB base64) continuam disponíveis como alternativa.
- **Suporte:** `support@kusart.com` · [Termos](https://kusart.com/terms) · [Privacidade](https://kusart.com/privacy)
- **Marca d'água e visibilidade:** resultados criados pelo MCP recebem por padrão a marca d'água da Kusart e, com OAuth, também são públicos por padrão (podem aparecer na comunidade Kusart). Os dois seguem as configurações da conta, as mesmas do site; membros e contas com saldo de pacote de créditos podem desativar a marca d'água ou manter os resultados privados (`set_watermark` / `set_visibility`), enquanto `set_copy_protection` está disponível para todas as contas; `get_my_settings` mostra o que vai valer. Com API Key, `is_public` e `copy_protection` seguem apenas os parâmetros da solicitação; chamadas diretas à API REST (fora do MCP) só recebem marca d'água com `watermark: true`.

## Licença

[MIT](../LICENSE)
