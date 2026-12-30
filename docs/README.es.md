<div align="center">

# Kusart MCP Server

**Servidor oficial remoto Model Context Protocol (MCP) de [Kusart](https://kusart.com)**

Genera ilustraciones anime, personajes originales (OC), stickers, retoques locales (inpainting), ampliaciones 4× y videos anime con IA directamente desde **Claude**, **ChatGPT / Codex**, **Gemini**, **DeepSeek**, **Grok**, **Cursor**, **VS Code**, **Windsurf**, **Cline** y **OpenClaw** — sin GPU local ni instalación de modelos.

[![Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20SSE-6366f1)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/MCP%20Tools-23%20Annotated-10b981)](#5-referencia-completa-de-23-herramientas)
[![Prompts](https://img.shields.io/badge/MCP%20Prompts-5%20Built--in-8b5cf6)](#4-cómo-usarlo-flujo-de-trabajo-y-ejemplos-de-prompts)
[![Models](https://img.shields.io/badge/Live%20Models-17%20Image%20%26%20Video-f59e0b)](#1-capacidades-principales-y-catálogo-de-modelos)
[![Free Credits](https://img.shields.io/badge/Free%20Credits-200%20Welcome%20%2B%20100%2Fday-ec4899)](#2-autenticación-y-cómo-obtener-una-api-key)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%7C%20API%20Key-0ea5e9)](#2-autenticación-y-cómo-obtener-una-api-key)
[![License](https://img.shields.io/badge/License-MIT-64748b)](../LICENSE)

[![Install in Cursor](https://img.shields.io/badge/Cursor-Install%20MCP-000000?logo=cursor)](https://cursor.com/en/install-mcp?name=kusart&config=eyJ1cmwiOiJodHRwczovL2FwaS5rdXNhLnBpY3MvYXBpL2dvL21jcCJ9) [![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20MCP-0098FF?logo=visualstudiocode)](https://insiders.vscode.dev/redirect/mcp/install?name=kusart&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.kusa.pics%2Fapi%2Fgo%2Fmcp%22%7D) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.kusart%2Fanime-6366f1)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.kusart) [![Glama](https://img.shields.io/badge/Glama-Listed-14b8a6)](https://glama.ai/mcp/servers/kazama-inc/kusart-mcp-server)

[English](../README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · **Español** · [Português](README.pt.md) · [Deutsch](README.de.md)

</div>

---

> **Endpoint MCP remoto (Streamable HTTP + SSE):** `https://api.kusa.pics/api/go/mcp`
>
> **Empieza gratis:** el primer inicio de sesión con OAuth 2.1 otorga automáticamente **200 créditos de bienvenida** + **100 créditos diarios** (sin tarjeta).
>
> **Configuración interactiva (8 idiomas):** **[kusart.com/es/mcp](https://kusart.com/es/mcp)** · [English](https://kusart.com/mcp) · [日本語](https://kusart.com/ja/mcp)

## Índice

1. [Capacidades principales y catálogo de modelos](#1-capacidades-principales-y-catálogo-de-modelos)
2. [Autenticación y cómo obtener una API Key](#2-autenticación-y-cómo-obtener-una-api-key)
3. [Conexión rápida por modelo de IA y cliente](#3-conexión-rápida-por-modelo-de-ia-y-cliente)
4. [Cómo usarlo: flujo de trabajo y ejemplos de prompts](#4-cómo-usarlo-flujo-de-trabajo-y-ejemplos-de-prompts)
5. [Referencia completa de 23 herramientas](#5-referencia-completa-de-23-herramientas)
6. [Endpoints de descubrimiento y ecosistema](#6-endpoints-de-descubrimiento-y-ecosistema)
7. [Seguridad, límites de gasto y preguntas frecuentes](#7-seguridad-límites-de-gasto-y-preguntas-frecuentes)

---

## 1. Capacidades principales y catálogo de modelos

Kusart MCP ofrece un flujo completo de producción anime e ilustración:

- **Generación anime e ilustración (9 modelos):** Cientos de estilos (`Kusa-Anima` 303 estilos, `Kusa-XL` 159 estilos), LoRAs personales y destacados, alta estética (`Niji Journey v7`), mezcla ponderada de estilos (`Kusa-Easy`), estilo pictórico (`Kusa-Krea2`), texto nítido para pósters y UI (`GPT Image`), y edición rápida/insignia (`Nano Banana` / `Nano Banana Pro` / `Kusa-Mix`).
- **Video IA y animación de personajes (4 modelos):** Videos anime con audio (`Seedance 2.0`, `MiniMax H3`), bailes y movimiento en 720p/1080p (`Kusa-Dance`) y control de primer y último fotograma (`Kusa-Unlimited`).
- **Edición OC, stickers, inpainting y ampliación 4× (4 modelos):** Cambia ropa, pose, expresión o fondo manteniendo al personaje (`OC Editor`), crea stickers con 1–3 emojis (`Emoji Workshop`), repinta áreas con pincel (`Inpaint`) o amplía hasta 4× para impresión (`Upscale`).
- **Selectores visuales interactivos en el chat:** Galerías de estilos, selector de LoRA, plantillas de video/baile, tu galería personal de Kusart, lienzo de máscara inpaint y comparador lado a lado.
- **Presupuesto gratuito antes de gastar:** `prepare_task` calcula parámetros y créditos exactos antes de que `create_task` realice ningún cobro.

### Catálogo de modelos activos (17 modelos)

Consulta `list_models` o [kusart.com/api-for-business/models](https://kusart.com/api-for-business/models) para ver versiones y tarifas actualizadas.

| Categoría | Modelo | Slug | Destacado |
| --- | --- | --- | --- |
| **Imagen** | Kusa-Anima | `kusa-anima` | Ilustración anime, 303 estilos y LoRAs personales/destacados |
| **Imagen** | Kusa-XL | `kusa-xl` | Ilustración anime clásica, 159 estilos e image-to-image |
| **Imagen** | Niji Journey v7 | `kusa-niji` | Ilustraciones anime de alta estética, 4 imágenes por ejecución |
| **Imagen** | Kusa-Mix | `kusa-mix` | Generación y edición multipropósito |
| **Imagen** | GPT Image | `gpt-image` | Incluye **GPT Image 2.6** (`gpt-image-2.6-flare` / `gpt-image-2.6-sunburst`) para ilustraciones detalladas y tipografía nítida en pósters, fichas OC y UI |
| **Imagen** | Kusa-Easy | `kusa-easy` | Mezcla de estilos por peso, acabado artesanal, lenguaje natural |
| **Imagen** | Kusa-Krea2 | `kusa-krea2` | Ilustración suave y pictórica con lenguaje natural |
| **Imagen** | Nano Banana | `kusa-flash` | Generación rápida, edición y estilos de merchandising |
| **Imagen** | Nano Banana Pro | `image-pro` | Generación insignia de alta precisión y edición compleja |
| **Video** | Seedance 2.0 | `kusa-video` | Video con referencias de imagen, video y audio con salida de audio |
| **Video** | MiniMax H3 | `kusa-motion` | Movimiento expresivo de personajes con audio sincronizado |
| **Video** | Kusa-Dance | `kusa-dance` | Transferencia de baile y movimiento (720p / 1080p; OAuth y API Key) |
| **Video** | Kusa-Unlimited | `kusa-unlimited` | Image-to-video con control de fotograma inicial y final |
| **Edición** | OC Editor | `oc-editor` | Edita ropa, pose, fondo o expresión conservando la identidad |
| **Edición** | Emoji Workshop | `emoji-workshop` | Genera stickers expresivos con una imagen OC + 1–3 emojis |
| **Edición** | Inpaint | `inpaint` | Repintado parcial con máscara de pincel (`pick_inpaint_area`) |
| **Edición** | Upscale | `upscale` | Ampliación hasta 4× para impresión y fondos de pantalla |

---

## 2. Autenticación y cómo obtener una API Key

| Aspecto | Método A: OAuth 2.1 (Recomendado) | Método B: API Key de Kusart (`X-API-Key`) |
| --- | --- | --- |
| **Configuración** | Pegar URL → iniciar sesión en navegador (PKCE + DCR) | Enviar cabecera `X-API-Key: <TU_API_KEY>` |
| **Ideal para** | Claude, Cursor, Codex, Gemini CLI | Grok API, clientes DeepSeek, scripts, CI y automatización |
| **Tarifa** | Precio de tu cuenta / membresía | Tarifa estándar de API (pool de cuota o créditos de cuenta) |
| **Control de gasto** | Límites por tarea y diarios en [Connected Apps](https://kusart.com/account/connected-apps) | Gestiona, desactiva o rota claves en [API Keys](https://kusart.com/api-for-business/keys) |
| **Funciones personales** | Incluye `pick_my_image`, LoRAs personales, `enhance_prompt` gratis y los 17 modelos | Los 17 modelos incluyendo `kusa-dance` y LoRAs públicos (`enhance_prompt`: 1 crédito; `pick_my_image` y LoRAs personales: solo OAuth) |

### Cómo solicitar tu API Key de Kusart (5 pasos)

1. **Inicia sesión:** Entra en [https://kusart.com](https://kusart.com) (o crea una cuenta gratuita).
2. **Abre la consola de API Keys:** Ve a **[https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys)**.
3. **Crea una clave nueva:** Haz clic en **Create API Key**, asigna una etiqueta (p. ej. `mcp-gemini`) y confirma.
4. **Cópiala al instante:** Por seguridad, la clave completa se muestra **una sola vez**. Guárdala como variable de entorno:
   ```bash
   export KUSART_API_KEY="tu_api_key"
   ```
5. **Envíala en la cabecera `X-API-Key`:** Usa `X-API-Key: <TU_API_KEY>` (no `Authorization: Bearer`). Consulta tu saldo con `get_balance`.

---

## 3. Conexión rápida por modelo de IA y cliente

Haz clic en cualquier panel para desplegar su configuración lista para copiar. *(Para pestañas interactivas con un clic, usa [kusart.com/mcp](https://kusart.com/mcp).)*

| Modelo IA / Cliente | Transporte | Autenticación recomendada | Ver |
| --- | --- | --- | --- |
| **Claude** (Web, Desktop, Claude Code) | Streamable HTTP nativo | OAuth 2.1 o `X-API-Key` | Desplegar |
| **ChatGPT & OpenAI Codex** | Streamable HTTP / Responses API | OAuth 2.1 o `X-API-Key` | Desplegar |
| **Gemini** (Gemini CLI / clientes Google MCP) | Streamable HTTP (`httpUrl`) | OAuth 2.1 o `X-API-Key` | Desplegar |
| **DeepSeek** (Cherry Studio / Cline / Claude Code) | HTTP mediante cliente MCP | `X-API-Key` | Desplegar |
| **Grok (xAI)** (xAI Responses API / clientes) | Remote MCP nativo (`type: "mcp"`) | `X-API-Key` | Desplegar |
| **Cursor** | Streamable HTTP nativo | OAuth 2.1 o `X-API-Key` | Desplegar |
| **VS Code (Copilot) & Windsurf** | Streamable HTTP nativo | OAuth 2.1 o `X-API-Key` | Desplegar |
| **Clientes MCP solo stdio** | Puente `mcp-remote` | `X-API-Key` o OAuth | Desplegar |

<details open>
<summary><strong>🟣 Claude — Claude Web, Desktop y Claude Code</strong></summary>

```bash
# OAuth 2.1 (recomendado, sin API key)
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# O con API key de Kusart
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```
En **Claude Web / Desktop**: **Settings → Connectors → Add custom connector** → pega `https://api.kusa.pics/api/go/mcp`.

</details>

<details>
<summary><strong>🟢 ChatGPT y OpenAI Codex</strong></summary>

```bash
codex mcp add kusart --url https://api.kusa.pics/api/go/mcp
```
O en `~/.codex/config.toml`:
```toml
[mcp_servers.kusart]
url = "https://api.kusa.pics/api/go/mcp"
http_headers = { "X-API-Key" = "YOUR_KUSART_API_KEY" }
```
**OpenAI Responses API:**
```json
{
  "model": "gpt-5",
  "input": "Lista los modelos anime de Kusart y cotiza una ilustración 1:1 en Kusa-Anima.",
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
<summary><strong>🔵 Gemini — Gemini CLI y clientes MCP de Google</strong></summary>

```bash
gemini mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# Con API Key (alcance global -s user)
gemini mcp add --transport http -s user kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```
O en `~/.gemini/settings.json` *(importante: Gemini CLI usa **`httpUrl`**, no `url`)*:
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
<summary><strong>🐳 DeepSeek — Cherry Studio, Cline / Roo Code y Claude Code + DeepSeek API</strong></summary>

El chat web de DeepSeek aún no aloja conectores MCP remotos nativos; conecta DeepSeek mediante un cliente compatible con MCP:

- **Cherry Studio / ChatWise / Open WebUI:** Elige DeepSeek, ve a **Settings → MCP Servers → Add Server** (`Streamable HTTP`, URL `https://api.kusa.pics/api/go/mcp`, cabecera `X-API-Key: YOUR_KUSART_API_KEY`).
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
- **Claude Code usando el endpoint compatible con Anthropic de DeepSeek:**
```bash
export ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
export ANTHROPIC_AUTH_TOKEN="${DEEPSEEK_API_KEY}"
export ANTHROPIC_MODEL="deepseek-chat"
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp --header "X-API-Key: ${KUSART_API_KEY}"
```

</details>

<details>
<summary><strong>⚫ Grok (xAI) — xAI Responses API Remote MCP y clientes</strong></summary>

```json
{
  "model": "grok-4",
  "input": "Usa Kusart MCP para listar los estilos anime de kusa-anima.",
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
También puedes usar Grok en Cursor / Cline / Cherry Studio con `https://api.kusa.pics/api/go/mcp` y la cabecera `X-API-Key`.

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
Añade `"headers": { "X-API-Key": "YOUR_KUSART_API_KEY" }` si prefieres API Key en lugar de OAuth 2.1.

</details>

<details>
<summary><strong>💻 VS Code (GitHub Copilot) y Windsurf</strong></summary>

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
<summary><strong>🔌 Clientes MCP solo stdio (vía <code>mcp-remote</code>)</strong></summary>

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

## 4. Cómo usarlo: flujo de trabajo y ejemplos de prompts

```text
Solicitud en lenguaje natural
  └─▶ pick_style / pick_lora / pick_template   (Gratis · selección visual)
        └─▶ prepare_task                       (Gratis · parámetros y presupuesto exacto)
              └─▶ Confirmación del usuario
                    └─▶ create_task            (Cargo de créditos · imagen en ~25 s)
                          └─▶ get_task         (URLs en alta resolución + siguientes pasos)
```

1. **Ilustración + selector de estilo:** *"Abre la galería de estilos acuarela en Kusa-Anima, cotiza un retrato de una sacerdotisa de cabello plateado bajo la lluvia y genéralo cuando confirme."*
2. **Comparación lado a lado:** *"Compara 3 modelos de Kusart para un póster de café cyberpunk y dime primero el precio total."*
3. **Video de baile 1080p:** *"Elige mi último personaje en Kusart, muéstrame plantillas de baile y anímalo en 1080p."*
4. **Edición OC, stickers y 4×:** *"Cambia su atuendo a abrigo de invierno con OC Editor, crea 3 stickers con Emoji Workshop y amplía la imagen 4×."*
5. **Saldo y límites:** *"Consulta mi saldo de créditos Kusart y mi límite OAuth de hoy."*

---

## 5. Referencia completa de 23 herramientas

Las 23 herramientas en vivo ([`tools.json`](https://api.kusa.pics/api/go/mcp/tools.json)) declaran las 4 anotaciones estándar MCP (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) junto con 5 prompts integrados (`anime_character_sheet`, `chibi_sticker_pack`, `outfit_swap`, `illust_to_video`, `character_poster`).

| Módulo | Herramientas | Acceso y costo |
| --- | --- | --- |
| **Descubrimiento, cotización y saldo** | `list_models`, `get_model`, `list_styles`, `prepare_task`, `get_balance` | Solo lectura · Gratis (OAuth / API Key) |
| **Selectores visuales, OCs y prompts** | `pick_style`, `pick_lora`, `pick_template`, `pick_dance_template`, `pick_my_image` (**solo OAuth**), `list_my_characters` (**solo OAuth**), `pick_inpaint_area`, `enhance_prompt` | Gratis (`enhance_prompt`: gratis OAuth / 1 crédito API Key) |
| **Generación y medios** | `create_task`, `compare_models`, `create_upload_link`, `check_upload`, `upload_image`, `upload_media` | Generaciones con cotización previa; subida directa gratis (imagen ≤10 MB, audio ≤20 MB, video ≤50 MB) |
| **Control de tareas** | `get_task` (solo lectura, `wait_seconds` hasta 60 s SSE / 45 s JSON), `cancel_task` (destructiva / idempotente) | Progreso SSE en vivo y cancelación |
| **Marca de agua, visibilidad y protección** | `get_my_settings` (solo lectura), `update_my_settings` (alias anteriores `set_watermark` / `set_visibility` / `set_copy_protection` aún compatibles) | Gratis (OAuth / API Key); miembros o cuentas con paquete de créditos pueden quitar la marca de agua o crear en privado |

---

## 6. Endpoints de descubrimiento y ecosistema

- **Endpoint MCP:** `https://api.kusa.pics/api/go/mcp`
- **Guía interactiva:** [https://kusart.com/mcp](https://kusart.com/mcp) · [日本語](https://kusart.com/ja/mcp)
- **SEP-2127 Server Card:** `https://kusart.com/.well-known/mcp.json` · `https://api.kusa.pics/.well-known/mcp.json`
- **OAuth 2.1 Discovery:** `https://api.kusa.pics/.well-known/oauth-protected-resource/api/go/mcp` · `https://api.kusa.pics/.well-known/oauth-authorization-server`
- **Índice LLMs:** [https://kusart.com/llms.txt](https://kusart.com/llms.txt)
- **Consola API Keys / Apps conectadas:** [kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys) · [kusart.com/account/connected-apps](https://kusart.com/account/connected-apps)
- **Kusart Agent Skills:** [Kazama-Inc/kusart-skills](https://github.com/Kazama-Inc/kusart-skills)

---

## 7. Seguridad, límites de gasto y preguntas frecuentes

- **Control de créditos:** `prepare_task` y `compare_models` cotizan antes de cobrar. Con OAuth 2.1 puedes fijar topes por tarea y diarios y revocarlos en cualquier momento.
- **Permisos OAuth 2.1:** solo `tasks:create`, `tasks:read` y `billing:read`.
- **Límite de subida:** recomienda **`create_upload_link` + `check_upload`** (subida HTTP directa sin base64: imagen ≤10 MB, audio ≤20 MB, video ≤50 MB); `upload_image` / `upload_media` (≤10 MB base64) siguen disponibles como respaldo.
- **Soporte:** `support@kusart.com` · [Términos](https://kusart.com/terms) · [Privacidad](https://kusart.com/privacy)
- **Marca de agua y visibilidad:** los resultados creados con MCP llevan la marca de agua de Kusart de forma predeterminada y, con OAuth, también son públicos de forma predeterminada (pueden aparecer en la comunidad de Kusart). Ambos siguen los ajustes de la cuenta, los mismos que usa la web; los miembros y las cuentas con saldo de paquete de créditos pueden quitar la marca de agua o mantener los resultados privados (`set_watermark` / `set_visibility`), mientras que `set_copy_protection` está disponible para todas las cuentas; `get_my_settings` muestra qué se aplicará. Con API Key, `is_public` y `copy_protection` siguen solo los parámetros de la solicitud; las llamadas directas a la API REST (sin MCP) solo llevan marca de agua con `watermark: true`.

## Licencia

[MIT](../LICENSE)
