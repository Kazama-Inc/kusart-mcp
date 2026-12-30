<div align="center">

# Kusart MCP Server

**Offizieller Remote Model Context Protocol (MCP) Server für [Kusart](https://kusart.com)**

Erstelle Anime-Illustrationen, Original Characters (OCs), Sticker, lokales Inpainting, 4×-Upscaling und KI-Anime-Videos direkt in **Claude**, **ChatGPT / Codex**, **Gemini**, **DeepSeek**, **Grok**, **Cursor**, **VS Code**, **Windsurf**, **Cline** und **OpenClaw** — ohne lokale GPU oder Modellinstallation.

[![Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20SSE-6366f1)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/MCP%20Tools-23%20Annotated-10b981)](#5-vollständige-tool-referenz-23-tools)
[![Prompts](https://img.shields.io/badge/MCP%20Prompts-5%20Built--in-8b5cf6)](#4-anwendung-workflow-und-prompt-beispiele)
[![Models](https://img.shields.io/badge/Live%20Models-17%20Image%20%26%20Video-f59e0b)](#1-kernfunktionen-und-modellmatrix)
[![Free Credits](https://img.shields.io/badge/Free%20Credits-200%20Welcome%20%2B%20100%2Fday-ec4899)](#2-authentifizierung-und-api-key-erstellen)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%7C%20API%20Key-0ea5e9)](#2-authentifizierung-und-api-key-erstellen)
[![License](https://img.shields.io/badge/License-MIT-64748b)](../LICENSE)

[![Install in Cursor](https://img.shields.io/badge/Cursor-Install%20MCP-000000?logo=cursor)](https://cursor.com/en/install-mcp?name=kusart&config=eyJ1cmwiOiJodHRwczovL2FwaS5rdXNhLnBpY3MvYXBpL2dvL21jcCJ9) [![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20MCP-0098FF?logo=visualstudiocode)](https://insiders.vscode.dev/redirect/mcp/install?name=kusart&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.kusa.pics%2Fapi%2Fgo%2Fmcp%22%7D) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.kusart%2Fanime-6366f1)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.kusart) [![Glama](https://img.shields.io/badge/Glama-Listed-14b8a6)](https://glama.ai/mcp/servers/kazama-inc/kusart-mcp-server)

[English](../README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português](README.pt.md) · **Deutsch**

</div>

---

> **Remote-MCP-Endpunkt (Streamable HTTP + SSE):** `https://api.kusa.pics/api/go/mcp`
>
> **Kostenlos starten:** Erste OAuth-2.1-Anmeldung gewährt automatisch **200 Willkommens-Credits** + **100 tägliche Credits** (keine Kreditkarte nötig).
>
> **Interaktive Einrichtung (8 Sprachen):** **[kusart.com/de/mcp](https://kusart.com/de/mcp)** · [English](https://kusart.com/mcp) · [日本語](https://kusart.com/ja/mcp)

## Inhaltsverzeichnis

1. [Kernfunktionen und Modellmatrix](#1-kernfunktionen-und-modellmatrix)
2. [Authentifizierung und API-Key erstellen](#2-authentifizierung-und-api-key-erstellen)
3. [Schnellverbindung nach KI-Modell und Client](#3-schnellverbindung-nach-ki-modell-und-client)
4. [Anwendung: Workflow und Prompt-Beispiele](#4-anwendung-workflow-und-prompt-beispiele)
5. [Vollständige Tool-Referenz (23 Tools)](#5-vollständige-tool-referenz-23-tools)
6. [Discovery-Endpunkte und Ökosystem](#6-discovery-endpunkte-und-ökosystem)
7. [Sicherheit, Ausgabenlimits und FAQ](#7-sicherheit-ausgabenlimits-und-faq)

---

## 1. Kernfunktionen und Modellmatrix

Kusart MCP deckt den gesamten Produktions-Workflow für Anime-Illustrationen und Videos ab:

- **Anime- & Illustrationsgenerierung (9 Modelle):** Hunderte Stile (`Kusa-Anima` 303 Stile, `Kusa-XL` 159 Stile), eigene & kuratierte Charakter-LoRAs, hochästhetische Kunst (`Niji Journey v7`), gewichtetes Stil-Blending (`Kusa-Easy`), malerischer Stil (`Kusa-Krea2`), klare Typografie für Poster & UI (`GPT Image`) sowie schnelle/Flaggschiff-Bearbeitung (`Nano Banana` / `Nano Banana Pro` / `Kusa-Mix`).
- **KI-Video & Charakteranimation (4 Modelle):** Anime-Videos mit Audio (`Seedance 2.0`, `MiniMax H3`), Tanz- und Bewegungsvorlagen in 720p/1080p (`Kusa-Dance`) sowie Start-/Endframe-Steuerung (`Kusa-Unlimited`).
- **OC-Bearbeitung, Sticker, Inpainting & 4×-Upscaling (4 Modelle):** Outfit, Pose, Ausdruck oder Hintergrund bei konstanter Charakteridentität ändern (`OC Editor`), Sticker aus 1–3 Emojis erstellen (`Emoji Workshop`), gezielt per Pinselmaske übermalen (`Inpaint`) oder bis 4× für den Druck vergrößern (`Upscale`).
- **Interaktive visuelle Picker im Chat:** Klickbare Stil-Galerien, LoRA-Picker, Video-/Tanzvorlagen, persönliche Kusart-Galerie, Inpaint-Pinselcanvas und Modellvergleich nebeneinander.
- **Kostenlose Vorkalkulation:** `prepare_task` löst Parameter auf und nennt den exakten Credit-Preis, bevor `create_task` etwas berechnet.

### Live-Modellkatalog (17 Modelle)

Aktuelle Versionen, Schemas und Credits findest du über `list_models` oder [kusart.com/api-for-business/models](https://kusart.com/api-for-business/models).

| Kategorie | Modell | Slug | Stärken |
| --- | --- | --- | --- |
| **Bild** | Kusa-Anima | `kusa-anima` | Anime-Illustration, 303 Stile, eigene & kuratierte LoRAs |
| **Bild** | Kusa-XL | `kusa-xl` | Klassische Anime-Illustration, 159 Stile, Image-to-Image |
| **Bild** | Niji Journey v7 | `kusa-niji` | Hochästhetische Anime-Illustrationen, 4 Bilder pro Lauf |
| **Bild** | Kusa-Mix | `kusa-mix` | Vielseitige Bildgenerierung und -bearbeitung |
| **Bild** | GPT Image | `gpt-image` | Inkl. **GPT Image 2.6** (`gpt-image-2.6-flare` / `gpt-image-2.6-sunburst`) für feine Illustrationen und klare Schrift für Poster, Layouts, OC-Karten und UI |
| **Bild** | Kusa-Easy | `kusa-easy` | Gewichtetes Stil-Blending, handgemalte Optik, natürliche Sprache |
| **Bild** | Kusa-Krea2 | `kusa-krea2` | Sanfte, malerische Illustration aus natürlicher Sprache |
| **Bild** | Nano Banana | `kusa-flash` | Schnelle Generierung, Bearbeitung und Merch-Stile |
| **Bild** | Nano Banana Pro | `image-pro` | Hochpräzises Flaggschiff für Generierung & komplexe Edits |
| **Video** | Seedance 2.0 | `kusa-video` | Video mit Bild-, Video- & Audio-Referenzen inkl. Tonausgabe |
| **Video** | MiniMax H3 | `kusa-motion` | Ausdrucksstarke Charakterbewegung mit synchronem Audio |
| **Video** | Kusa-Dance | `kusa-dance` | Tanz- & Bewegungstransfer (720p / 1080p; OAuth & API-Key) |
| **Video** | Kusa-Unlimited | `kusa-unlimited` | Image-to-Video mit Start- und Endframe-Steuerung |
| **Bearbeitung** | OC Editor | `oc-editor` | Ändert Outfit, Pose, Hintergrund oder Mimik bei gleicher Identität |
| **Bearbeitung** | Emoji Workshop | `emoji-workshop` | Erzeugt Sticker aus Charakterbild + 1–3 Emojis |
| **Bearbeitung** | Inpaint | `inpaint` | Lokales Übermalen mit Pinselmaske (`pick_inpaint_area`) |
| **Bearbeitung** | Upscale | `upscale` | Bis zu 4× Vergrößerung für Druck und Wallpaper |

---

## 2. Authentifizierung und API-Key erstellen

| Merkmal | Methode A: OAuth 2.1 Login (Empfohlen) | Methode B: Kusart API-Key (`X-API-Key`) |
| --- | --- | --- |
| **Einrichtung** | URL einfügen → Browser-Login (PKCE + DCR) | HTTP-Header `X-API-Key: <DEIN_API_KEY>` senden |
| **Ideal für** | Claude, Cursor, Codex, Gemini CLI | Grok API, DeepSeek-Clients, Skripte, CI & Automatisierung |
| **Abrechnung** | Konto-/Mitgliedspreis | Standard-API-Preis (Kontingent-Pool oder Konto-Credits) |
| **Kostenkontrolle** | Pro-Task- & Tageslimits unter [Connected Apps](https://kusart.com/account/connected-apps) | Erstellen, sperren & rotieren unter [API Keys](https://kusart.com/api-for-business/keys) |
| **Persönliche Tools** | Schaltet `pick_my_image`, eigene LoRAs, kostenloses `enhance_prompt` & alle 17 Modelle frei | Alle 17 Modelle inkl. `kusa-dance` & öffentliche LoRAs (`enhance_prompt`: 1 Credit; `pick_my_image` & eigene LoRAs: nur OAuth) |

### Kusart API-Key in 5 Schritten erhalten

1. **Anmelden:** Melde dich unter [https://kusart.com](https://kusart.com) an (oder erstelle ein kostenloses Konto).
2. **API-Key-Konsole öffnen:** Öffne **[https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys)**.
3. **Schlüssel erstellen:** Klicke auf **Create API Key**, vergib einen Namen (z. B. `mcp-gemini`) und bestätige.
4. **Sofort kopieren:** Aus Sicherheitsgründen wird der vollständige Schlüssel **nur einmal** angezeigt. Speichere ihn als Umgebungsvariable:
   ```bash
   export KUSART_API_KEY="dein_api_key"
   ```
5. **Per `X-API-Key`-Header senden:** Nutze `X-API-Key: <DEIN_API_KEY>` (nicht `Authorization: Bearer`). Den Kontostand prüfst du jederzeit mit `get_balance`.

---

## 3. Schnellverbindung nach KI-Modell und Client

Klicke auf einen Client, um die fertige Konfiguration auszuklappen. *(Für echte interaktive Tabs nutze [kusart.com/mcp](https://kusart.com/mcp).)*

| KI-Modell / Client | Transport | Empfohlene Auth | Öffnen |
| --- | --- | --- | --- |
| **Claude** (Web, Desktop, Claude Code) | Natives Streamable HTTP | OAuth 2.1 oder `X-API-Key` | Aufklappen |
| **ChatGPT & OpenAI Codex** | Streamable HTTP / Responses API | OAuth 2.1 oder `X-API-Key` | Aufklappen |
| **Gemini** (Gemini CLI / Google MCP Clients) | Streamable HTTP (`httpUrl`) | OAuth 2.1 oder `X-API-Key` | Aufklappen |
| **DeepSeek** (Cherry Studio / Cline / Claude Code) | HTTP über MCP-Client | `X-API-Key` | Aufklappen |
| **Grok (xAI)** (xAI Responses API / Clients) | Natives Remote MCP (`type: "mcp"`) | `X-API-Key` | Aufklappen |
| **Cursor** | Natives Streamable HTTP | OAuth 2.1 oder `X-API-Key` | Aufklappen |
| **VS Code (Copilot) & Windsurf** | Natives Streamable HTTP | OAuth 2.1 oder `X-API-Key` | Aufklappen |
| **Reine stdio-MCP-Clients** | `mcp-remote`-Bridge | `X-API-Key` oder OAuth | Aufklappen |

<details open>
<summary><strong>🟣 Claude — Claude Web, Desktop & Claude Code</strong></summary>

```bash
# OAuth 2.1 Login (empfohlen, kein API-Key nötig)
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# Oder mit Kusart API-Key
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```
In **Claude Web / Desktop**: **Settings → Connectors → Add custom connector** → `https://api.kusa.pics/api/go/mcp` einfügen.

</details>

<details>
<summary><strong>🟢 ChatGPT & OpenAI Codex</strong></summary>

```bash
codex mcp add kusart --url https://api.kusa.pics/api/go/mcp
```
Oder in `~/.codex/config.toml`:
```toml
[mcp_servers.kusart]
url = "https://api.kusa.pics/api/go/mcp"
http_headers = { "X-API-Key" = "YOUR_KUSART_API_KEY" }
```
**OpenAI Responses API:**
```json
{
  "model": "gpt-5",
  "input": "Liste alle Kusart-Anime-Modelle auf und kalkuliere eine 1:1-Illustration in Kusa-Anima.",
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
<summary><strong>🔵 Gemini — Gemini CLI & Google MCP Clients</strong></summary>

```bash
gemini mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# Mit API-Key (global via -s user)
gemini mcp add --transport http -s user kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```
Oder in `~/.gemini/settings.json` *(wichtig: Gemini CLI erwartet **`httpUrl`**, nicht `url`)*:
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
<summary><strong>🐳 DeepSeek — Cherry Studio, Cline / Roo Code & Claude Code + DeepSeek API</strong></summary>

Der DeepSeek-Webchat bietet noch keinen nativen Remote-MCP-Connector. Verbinde DeepSeek über einen MCP-fähigen Client:

- **Cherry Studio / ChatWise / Open WebUI:** DeepSeek auswählen, dann **Settings → MCP Servers → Add Server** (`Streamable HTTP`, URL `https://api.kusa.pics/api/go/mcp`, Header `X-API-Key: YOUR_KUSART_API_KEY`).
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
- **Claude Code mit dem Anthropic-kompatiblen DeepSeek-Endpunkt:**
```bash
export ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
export ANTHROPIC_AUTH_TOKEN="${DEEPSEEK_API_KEY}"
export ANTHROPIC_MODEL="deepseek-chat"
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp --header "X-API-Key: ${KUSART_API_KEY}"
```

</details>

<details>
<summary><strong>⚫ Grok (xAI) — xAI Responses API Remote MCP & Clients</strong></summary>

```json
{
  "model": "grok-4",
  "input": "Nutze Kusart MCP, um verfügbare Anime-Stile für kusa-anima aufzulisten.",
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
Ebenso nutzbar mit Grok in Cursor / Cline / Cherry Studio über `https://api.kusa.pics/api/go/mcp` und den Header `X-API-Key`.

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
Ergänze `"headers": { "X-API-Key": "YOUR_KUSART_API_KEY" }`, falls du API-Key statt OAuth 2.1 bevorzugst.

</details>

<details>
<summary><strong>💻 VS Code (GitHub Copilot) & Windsurf</strong></summary>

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
<summary><strong>🔌 Reine stdio-MCP-Clients (über <code>mcp-remote</code>)</strong></summary>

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

## 4. Anwendung: Workflow und Prompt-Beispiele

```text
Anfrage in natürlicher Sprache
  └─▶ pick_style / pick_lora / pick_template   (Kostenlos · visuelle Auswahl)
        └─▶ prepare_task                       (Kostenlos · Parameter & exakter Preis)
              └─▶ Bestätigung durch Nutzer
                    └─▶ create_task            (Abbuchung · Bild in ~25 s)
                          └─▶ get_task         (HD-URLs + nächste Schritte)
```

1. **Illustration + Stil-Galerie:** *„Öffne die Aquarell-Galerie in Kusa-Anima, kalkuliere eine Schrein-Priesterin mit silbernem Haar im Regen und generiere nach meiner Bestätigung.“*
2. **Modellvergleich:** *„Vergleiche 3 Kusart-Modelle für ein Cyberpunk-Café-Poster und nenne zuerst den Gesamtpreis.“*
3. **1080p-Tanzvideo:** *„Wähle mein neuestes OC-Bild aus Kusart, zeige Tanzvorlagen und animiere es in 1080p.“*
4. **OC-Edit, Sticker & 4×:** *„Ändere ihr Outfit mit OC Editor in einen Wintermantel, erstelle 3 Sticker mit Emoji Workshop und skaliere das Hauptbild 4× hoch.“*
5. **Guthaben & Limits:** *„Prüfe mein Kusart-Guthaben und mein heutiges OAuth-Limit.“*

---

## 5. Vollständige Tool-Referenz (23 Tools)

Alle 23 Live-Tools ([`tools.json`](https://api.kusa.pics/api/go/mcp/tools.json)) deklarieren die 4 Standard-MCP-Annotationen (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) sowie 5 integrierte Slash-Prompts (`anime_character_sheet`, `chibi_sticker_pack`, `outfit_swap`, `illust_to_video`, `character_poster`).

| Modul | Tools | Zugang & Kosten |
| --- | --- | --- |
| **Discovery, Kalkulation & Guthaben** | `list_models`, `get_model`, `list_styles`, `prepare_task`, `get_balance` | Nur Lesen · Kostenlos (OAuth / API-Key) |
| **Visuelle Picker, OC-Bibliothek & Prompts** | `pick_style`, `pick_lora`, `pick_template`, `pick_dance_template`, `pick_my_image` (**nur OAuth**), `list_my_characters` (**nur OAuth**), `pick_inpaint_area`, `enhance_prompt` | Kostenlos (`enhance_prompt`: gratis OAuth / 1 Credit API-Key) |
| **Generierung & Medien-Upload** | `create_task`, `compare_models`, `create_upload_link`, `check_upload`, `upload_image`, `upload_media` | Kostenpflichtig nach Kalkulation; Direkt-Upload gratis (Bild ≤10 MB, Audio ≤20 MB, Video ≤50 MB) |
| **Task-Steuerung** | `get_task` (nur Lesen, `wait_seconds` bis 60 s SSE / 45 s JSON), `cancel_task` (destruktiv / idempotent) | SSE-Live-Fortschritt & Abbruch |
| **Wasserzeichen, Sichtbarkeit & Kopierschutz** | `get_my_settings` (nur Lesen), `update_my_settings` (Legacy-Aliase `set_watermark` / `set_visibility` / `set_copy_protection` weiter unterstützt) | Kostenlos (OAuth / API-Key); Mitglieder oder Credit-Paket-Konten können Wasserzeichen abschalten oder privat erstellen |

---

## 6. Discovery-Endpunkte und Ökosystem

- **MCP-Endpunkt:** `https://api.kusa.pics/api/go/mcp`
- **Interaktiver Guide:** [https://kusart.com/mcp](https://kusart.com/mcp) · [日本語](https://kusart.com/ja/mcp)
- **SEP-2127 Server Card:** `https://kusart.com/.well-known/mcp.json` · `https://api.kusa.pics/.well-known/mcp.json`
- **OAuth 2.1 Discovery:** `https://api.kusa.pics/.well-known/oauth-protected-resource/api/go/mcp` · `https://api.kusa.pics/.well-known/oauth-authorization-server`
- **LLMs-Index:** [https://kusart.com/llms.txt](https://kusart.com/llms.txt)
- **API-Keys / Verbundene Apps:** [kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys) · [kusart.com/account/connected-apps](https://kusart.com/account/connected-apps)
- **Kusart Agent Skills:** [Kazama-Inc/kusart-skills](https://github.com/Kazama-Inc/kusart-skills)

---

## 7. Sicherheit, Ausgabenlimits und FAQ

- **Schutz vor unerwarteten Kosten:** `prepare_task` und `compare_models` nennen vor jeder Abbuchung den exakten Preis. Mit OAuth 2.1 lassen sich feste Pro-Task- und Tageslimits setzen und jederzeit widerrufen.
- **OAuth-2.1-Berechtigungen:** nur `tasks:create`, `tasks:read` und `billing:read`.
- **Upload-Limit:** Empfohlen über **`create_upload_link` + `check_upload`** (Direkt-Upload ohne Base64: Bild ≤10 MB, Audio ≤20 MB, Video ≤50 MB); `upload_image` / `upload_media` (≤10 MB Base64) bleiben als Fallback verfügbar.
- **Support:** `support@kusart.com` · [AGB](https://kusart.com/terms) · [Datenschutz](https://kusart.com/privacy)
- **Wasserzeichen und Sichtbarkeit:** Über MCP erstellte Ergebnisse bekommen standardmäßig das Kusart-Wasserzeichen und sind mit OAuth standardmäßig öffentlich (sie können in der Kusart-Community erscheinen). Beides folgt den Kontoeinstellungen, denselben wie auf der Website; Mitglieder sowie Konten mit Credit-Paket-Guthaben können das Wasserzeichen abschalten oder Ergebnisse privat halten (`set_watermark` / `set_visibility`); `set_copy_protection` steht allen Konten offen, `get_my_settings` zeigt, was gilt. Mit API-Key folgen `is_public` und `copy_protection` nur dem jeweiligen Request; direkte REST-API-Aufrufe (ohne MCP) bekommen nur mit `watermark: true` ein Wasserzeichen.

## Lizenz

[MIT](../LICENSE)
