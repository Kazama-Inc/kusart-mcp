<div align="center">

# Kusart MCP Server

**Serveur officiel distant Model Context Protocol (MCP) pour [Kusart](https://kusart.com)**

Générez des illustrations anime, personnages originaux (OC), stickers, retouches locales (inpainting), agrandissements 4× et vidéos anime par IA directement depuis **Claude**, **ChatGPT / Codex**, **Gemini**, **DeepSeek**, **Grok**, **Cursor**, **VS Code**, **Windsurf**, **Cline** et **OpenClaw** — sans GPU local ni installation de modèle.

[![Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20SSE-6366f1)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/MCP%20Tools-23%20Annotated-10b981)](#5-référence-complète-des-23-outils)
[![Prompts](https://img.shields.io/badge/MCP%20Prompts-5%20Built--in-8b5cf6)](#4-mode-demploi--workflow-et-exemples-de-prompts)
[![Models](https://img.shields.io/badge/Live%20Models-17%20Image%20%26%20Video-f59e0b)](#1-capacités-principales-et-catalogue-des-modèles)
[![Free Credits](https://img.shields.io/badge/Free%20Credits-200%20Welcome%20%2B%20100%2Fday-ec4899)](#2-authentification-et-obtention-dune-clé-api)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%7C%20API%20Key-0ea5e9)](#2-authentification-et-obtention-dune-clé-api)
[![License](https://img.shields.io/badge/License-MIT-64748b)](../LICENSE)

[![Install in Cursor](https://img.shields.io/badge/Cursor-Install%20MCP-000000?logo=cursor)](https://cursor.com/en/install-mcp?name=kusart&config=eyJ1cmwiOiJodHRwczovL2FwaS5rdXNhLnBpY3MvYXBpL2dvL21jcCJ9) [![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20MCP-0098FF?logo=visualstudiocode)](https://insiders.vscode.dev/redirect/mcp/install?name=kusart&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.kusa.pics%2Fapi%2Fgo%2Fmcp%22%7D) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.kusart%2Fanime-6366f1)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.kusart) [![Glama](https://img.shields.io/badge/Glama-Listed-14b8a6)](https://glama.ai/mcp/servers/kazama-inc/kusart-mcp-server)

[English](../README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Français** · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md)

</div>

---

> **Endpoint MCP distant (Streamable HTTP + SSE) :** `https://api.kusa.pics/api/go/mcp`
>
> **Démarrer gratuitement :** la première connexion OAuth 2.1 offre automatiquement **200 crédits de bienvenue** + **100 crédits quotidiens** (sans carte bancaire).
>
> **Configuration interactive (8 langues) :** **[kusart.com/fr/mcp](https://kusart.com/fr/mcp)** · [English](https://kusart.com/mcp) · [日本語](https://kusart.com/ja/mcp)

## Sommaire

1. [Capacités principales et catalogue des modèles](#1-capacités-principales-et-catalogue-des-modèles)
2. [Authentification et obtention d'une clé API](#2-authentification-et-obtention-dune-clé-api)
3. [Connexion rapide par modèle IA et client](#3-connexion-rapide-par-modèle-ia-et-client)
4. [Mode d'emploi : workflow et exemples de prompts](#4-mode-demploi--workflow-et-exemples-de-prompts)
5. [Référence complète des 23 outils](#5-référence-complète-des-23-outils)
6. [Endpoints de découverte et écosystème](#6-endpoints-de-découverte-et-écosystème)
7. [Sécurité, plafonds de dépenses et FAQ](#7-sécurité-plafonds-de-dépenses-et-faq)

---

## 1. Capacités principales et catalogue des modèles

Kusart MCP couvre l'ensemble du flux de création anime et illustration, bien au-delà d'un simple générateur texte-image :

- **Génération anime et illustration (9 modèles) :** Des centaines de styles sélectionnés (`Kusa-Anima` 303 styles, `Kusa-XL` 159 styles), LoRA personnels et mis en avant, illustrations haute esthétique (`Niji Journey v7`), mélange pondéré de styles (`Kusa-Easy`), rendu pictural (`Kusa-Krea2`), typographie nette pour affiches et UI (`GPT Image`), et édition rapide/phare (`Nano Banana` / `Nano Banana Pro` / `Kusa-Mix`).
- **Vidéo IA et animation de personnages (4 modèles) :** Animez vos illustrations avec audio (`Seedance 2.0`, `MiniMax H3`), appliquez des modèles de danse/mouvement en 720p/1080p (`Kusa-Dance`) ou contrôlez première et dernière image (`Kusa-Unlimited`).
- **Édition de personnage, stickers, inpainting et agrandissement 4× (4 modèles) :** Changez tenue, pose, expression ou décor tout en préservant l'identité (`OC Editor`), créez des stickers expressifs avec 1 à 3 emojis (`Emoji Workshop`), repeignez une zone masquée au pinceau (`Inpaint`) ou agrandissez jusqu'à 4× pour l'impression (`Upscale`).
- **Sélecteurs visuels interactifs dans le chat :** Galeries de styles, sélecteur LoRA, modèles vidéo/danse, votre galerie personnelle Kusart, pinceau de masque inpaint et comparaison multi-modèles côte à côte. Les clients texte reçoivent des planches numérotées.
- **Devis gratuit avant chaque dépense :** `prepare_task` résout les paramètres et affiche le coût exact avant que `create_task` ne débite des crédits.

### Catalogue des modèles en ligne (17 modèles)

Consultez `list_models` ou [kusart.com/api-for-business/models](https://kusart.com/api-for-business/models) pour les versions et tarifs en temps réel.

| Catégorie | Modèle | Slug | Points forts |
| --- | --- | --- | --- |
| **Image** | Kusa-Anima | `kusa-anima` | Illustration anime, 303 styles et LoRA personnalisés/vedettes |
| **Image** | Kusa-XL | `kusa-xl` | Illustration anime classique, 159 styles et image-to-image |
| **Image** | Niji Journey v7 | `kusa-niji` | Illustrations haute esthétique, 4 images par exécution |
| **Image** | Kusa-Mix | `kusa-mix` | Génération et édition d'images polyvalentes |
| **Image** | GPT Image | `gpt-image` | Inclut **GPT Image 2.6** (`gpt-image-2.6-flare` / `gpt-image-2.6-sunburst`) pour illustrations soignées et lettrage net sur affiches, cartes OC et UI |
| **Image** | Kusa-Easy | `kusa-easy` | Mélange pondéré de styles, rendu peint à la main, langage naturel |
| **Image** | Kusa-Krea2 | `kusa-krea2` | Illustrations douces et picturales en langage naturel |
| **Image** | Nano Banana | `kusa-flash` | Génération rapide, édition et styles produits dérivés |
| **Image** | Nano Banana Pro | `image-pro` | Modèle phare haute précision et édition complexe |
| **Vidéo** | Seedance 2.0 | `kusa-video` | Vidéo guidée par références image, vidéo et audio avec son |
| **Vidéo** | MiniMax H3 | `kusa-motion` | Mouvement expressif de personnage avec audio synchronisé |
| **Vidéo** | Kusa-Dance | `kusa-dance` | Danse et transfert de mouvement (720p / 1080p ; OAuth et clé API) |
| **Vidéo** | Kusa-Unlimited | `kusa-unlimited` | Image-to-video spécialisé avec première et dernière image |
| **Édition** | OC Editor | `oc-editor` | Modifie tenue, pose, décor ou expression en gardant le personnage |
| **Édition** | Emoji Workshop | `emoji-workshop` | Génère des stickers à partir d'un personnage + 1 à 3 emojis |
| **Édition** | Inpaint | `inpaint` | Retouche ciblée via masque au pinceau (`pick_inpaint_area`) |
| **Édition** | Upscale | `upscale` | Agrandissement jusqu'à 4× pour impression et fonds d'écran |

---

## 2. Authentification et obtention d'une clé API

| Critère | Méthode A : Connexion OAuth 2.1 (Recommandé) | Méthode B : Clé API Kusart (`X-API-Key`) |
| --- | --- | --- |
| **Configuration** | Coller l'URL → connexion navigateur (PKCE + DCR) | Envoyer l'en-tête `X-API-Key: <VOTRE_CLE_API>` |
| **Idéal pour** | Claude, Cursor, Codex, Gemini CLI | API Grok, clients DeepSeek, scripts, CI et automatisation |
| **Tarification** | Tarif membre / compte personnel | Tarif API standard (quota dédié ou crédits du compte) |
| **Contrôle des coûts** | Plafonds par tâche et quotidiens sur [Connected Apps](https://kusart.com/account/connected-apps) | Création, désactivation et rotation sur [API Keys](https://kusart.com/api-for-business/keys) |
| **Fonctions perso** | Active `pick_my_image`, LoRA personnels, `enhance_prompt` gratuit et les 17 modèles | Les 17 modèles dont `kusa-dance` et LoRA publics (`enhance_prompt` : 1 crédit ; `pick_my_image` et LoRA personnels : OAuth seul) |

### Obtenir une clé API Kusart en 5 étapes

1. **Connectez-vous à Kusart :** Ouvrez [https://kusart.com](https://kusart.com) et connectez-vous (ou créez un compte gratuit).
2. **Ouvrez la console des clés API :** Rendez-vous sur **[https://kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys)**.
3. **Créez une clé :** Cliquez sur **Create API Key**, donnez-lui un nom clair (ex. `mcp-gemini`) puis validez.
4. **Copiez-la immédiatement :** Pour votre sécurité, la clé complète n'est affichée **qu'une seule fois**. Enregistrez-la dans une variable d'environnement :
   ```bash
   export KUSART_API_KEY="votre_cle_api"
   ```
5. **Transmettez-la via `X-API-Key` :** Utilisez l'en-tête `X-API-Key: <VOTRE_CLE_API>` (et non `Authorization: Bearer`). Consultez votre solde à tout moment via `get_balance`.

---

## 3. Connexion rapide par modèle IA et client

Cliquez sur un panneau ci-dessous pour afficher sa configuration prête à copier. *(GitHub Markdown ne gérant pas les onglets JS, utilisez [kusart.com/mcp](https://kusart.com/mcp) pour des onglets interactifs.)*

| Modèle IA / Client | Transport | Authentification recommandée | Action |
| --- | --- | --- | --- |
| **Claude** (Web, Desktop, Claude Code) | Streamable HTTP natif | OAuth 2.1 ou `X-API-Key` | Déplier |
| **ChatGPT & OpenAI Codex** | Streamable HTTP / Responses API | OAuth 2.1 ou `X-API-Key` | Déplier |
| **Gemini** (Gemini CLI / clients Google MCP) | Streamable HTTP (`httpUrl`) | OAuth 2.1 ou `X-API-Key` | Déplier |
| **DeepSeek** (Cherry Studio / Cline / Claude Code) | HTTP via client MCP | `X-API-Key` | Déplier |
| **Grok (xAI)** (xAI Responses API / clients) | Remote MCP natif (`type: "mcp"`) | `X-API-Key` | Déplier |
| **Cursor** | Streamable HTTP natif | OAuth 2.1 ou `X-API-Key` | Déplier |
| **VS Code (Copilot) & Windsurf** | Streamable HTTP natif | OAuth 2.1 ou `X-API-Key` | Déplier |
| **Clients MCP stdio uniquement** | Pont `mcp-remote` | `X-API-Key` ou OAuth | Déplier |

<details open>
<summary><strong>🟣 Claude — Claude Web, Desktop & Claude Code</strong></summary>

```bash
# Connexion OAuth 2.1 (recommandée, sans clé API)
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# Ou avec une clé API Kusart
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```
Dans **Claude Web / Desktop** : **Settings → Connectors → Add custom connector** → collez `https://api.kusa.pics/api/go/mcp`.

</details>

<details>
<summary><strong>🟢 ChatGPT & OpenAI Codex</strong></summary>

```bash
codex mcp add kusart --url https://api.kusa.pics/api/go/mcp
```
Ou dans `~/.codex/config.toml` :
```toml
[mcp_servers.kusart]
url = "https://api.kusa.pics/api/go/mcp"
http_headers = { "X-API-Key" = "YOUR_KUSART_API_KEY" }
```
**OpenAI Responses API :**
```json
{
  "model": "gpt-5",
  "input": "Liste les modèles anime Kusart et estime une illustration 1:1 avec Kusa-Anima.",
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
<summary><strong>🔵 Gemini — Gemini CLI & clients MCP Google</strong></summary>

```bash
gemini mcp add --transport http kusart https://api.kusa.pics/api/go/mcp

# Avec clé API (portée globale -s user)
gemini mcp add --transport http -s user kusart https://api.kusa.pics/api/go/mcp \
  --header "X-API-Key: ${KUSART_API_KEY}"
```
Ou dans `~/.gemini/settings.json` *(note : Gemini CLI attend **`httpUrl`**, pas `url`)* :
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

Le chat web DeepSeek ne propose pas encore de connecteur MCP natif. Connectez DeepSeek via un client MCP compatible :

- **Cherry Studio / ChatWise / Open WebUI :** Choisissez DeepSeek, puis **Settings → MCP Servers → Add Server** (`Streamable HTTP`, URL `https://api.kusa.pics/api/go/mcp`, en-tête `X-API-Key: YOUR_KUSART_API_KEY`).
- **Cline / Roo Code :**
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
- **Claude Code avec l'endpoint compatible Anthropic de DeepSeek :**
```bash
export ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
export ANTHROPIC_AUTH_TOKEN="${DEEPSEEK_API_KEY}"
export ANTHROPIC_MODEL="deepseek-chat"
claude mcp add --transport http kusart https://api.kusa.pics/api/go/mcp --header "X-API-Key: ${KUSART_API_KEY}"
```

</details>

<details>
<summary><strong>⚫ Grok (xAI) — xAI Responses API Remote MCP & clients</strong></summary>

**xAI Responses API (natif) :**
```json
{
  "model": "grok-4",
  "input": "Utilise Kusart MCP pour lister les styles disponibles pour kusa-anima.",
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
Ou utilisez Grok dans Cursor / Cline / Cherry Studio avec l'URL `https://api.kusa.pics/api/go/mcp` et l'en-tête `X-API-Key`.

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
Ajoutez `"headers": { "X-API-Key": "YOUR_KUSART_API_KEY" }` si vous préférez la clé API à OAuth 2.1.

</details>

<details>
<summary><strong>💻 VS Code (GitHub Copilot) & Windsurf</strong></summary>

**VS Code (`.vscode/mcp.json`) :**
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
**Windsurf (`~/.codeium/windsurf/mcp_config.json`) :**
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
<summary><strong>🔌 Clients MCP stdio uniquement (via <code>mcp-remote</code>)</strong></summary>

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

## 4. Mode d'emploi : workflow et exemples de prompts

```text
Demande en langage naturel
  └─▶ pick_style / pick_lora / pick_template   (Gratuit · choix visuel)
        └─▶ prepare_task                       (Gratuit · paramètres & devis exact)
              └─▶ Validation utilisateur
                    └─▶ create_task            (Débit crédits · image en ~25 s)
                          └─▶ get_task         (URLs HD + actions suivantes)
```

1. **Illustration + galerie de styles :** *« Ouvre la galerie aquarelle dans Kusa-Anima, estime le coût d'un portrait d'une prêtresse aux cheveux argentés sous la pluie, puis génère après ma confirmation. »*
2. **Comparaison côte à côte :** *« Compare 3 modèles Kusart sur une affiche de café cyberpunk et donne-moi d'abord le prix total. »*
3. **Animation danse 1080p :** *« Choisis ma dernière image OC sur Kusart, montre-moi les modèles de danse et anime-la en 1080p. »*
4. **Édition OC, stickers & 4× :** *« Change sa tenue en manteau d'hiver avec OC Editor, crée 3 stickers avec Emoji Workshop et agrandis l'image en 4×. »*
5. **Solde et plafonds :** *« Vérifie mon solde Kusart et mes plafonds OAuth du jour. »*

---

## 5. Référence complète des 23 outils

Les 23 outils en ligne ([`tools.json`](https://api.kusa.pics/api/go/mcp/tools.json)) déclarent les 4 annotations MCP standard (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) ainsi que 5 prompts slash intégrés (`anime_character_sheet`, `chibi_sticker_pack`, `outfit_swap`, `illust_to_video`, `character_poster`).

| Module | Outils | Accès et tarif |
| --- | --- | --- |
| **Découverte, devis et solde** | `list_models`, `get_model`, `list_styles`, `prepare_task`, `get_balance` | Lecture seule · Gratuit (OAuth / API Key) |
| **Sélecteurs visuels, OC et prompts** | `pick_style`, `pick_lora`, `pick_template`, `pick_dance_template`, `pick_my_image` (**OAuth seul**), `list_my_characters` (**OAuth seul**), `pick_inpaint_area`, `enhance_prompt` | Gratuit (`enhance_prompt` : gratuit OAuth / 1 crédit API Key) |
| **Génération et médias** | `create_task`, `compare_models`, `create_upload_link`, `check_upload`, `upload_image`, `upload_media` | Générations facturées après devis ; upload direct gratuit (image ≤10 Mo, audio ≤20 Mo, vidéo ≤50 Mo) |
| **Contrôle des tâches** | `get_task` (lecture seule, `wait_seconds` jusqu'à 60 s SSE / 45 s JSON), `cancel_task` (destructif / idempotent) | Suivi SSE temps réel et annulation |
| **Filigrane, visibilité et protection** | `get_my_settings` (lecture seule), `update_my_settings` (anciens noms `set_watermark` / `set_visibility` / `set_copy_protection` toujours pris en charge) | Gratuit (OAuth / clé API) ; membres ou comptes avec pack de crédits peuvent retirer le filigrane ou créer en privé |

---

## 6. Endpoints de découverte et écosystème

- **Endpoint MCP :** `https://api.kusa.pics/api/go/mcp`
- **Guide interactif :** [https://kusart.com/mcp](https://kusart.com/mcp) · [日本語](https://kusart.com/ja/mcp)
- **SEP-2127 Server Card :** `https://kusart.com/.well-known/mcp.json` · `https://api.kusa.pics/.well-known/mcp.json`
- **OAuth 2.1 Discovery :** `https://api.kusa.pics/.well-known/oauth-protected-resource/api/go/mcp` · `https://api.kusa.pics/.well-known/oauth-authorization-server`
- **Index LLMs :** [https://kusart.com/llms.txt](https://kusart.com/llms.txt)
- **Console API Keys / Apps connectées :** [kusart.com/api-for-business/keys](https://kusart.com/api-for-business/keys) · [kusart.com/account/connected-apps](https://kusart.com/account/connected-apps)
- **Kusart Agent Skills :** [Kazama-Inc/kusart-skills](https://github.com/Kazama-Inc/kusart-skills)

---

## 7. Sécurité, plafonds de dépenses et FAQ

- **Protection des crédits :** `prepare_task` et `compare_models` affichent toujours un devis avant facturation. OAuth 2.1 permet de fixer des plafonds par tâche et par jour révocables à tout moment.
- **Scopes OAuth 2.1 :** uniquement `tasks:create`, `tasks:read`, `billing:read`.
- **Limite d'upload :** privilégiez **`create_upload_link` + `check_upload`** (upload HTTP direct sans base64 : image ≤10 Mo, audio ≤20 Mo, vidéo ≤50 Mo) ; `upload_image` / `upload_media` (≤10 Mo en base64) restent disponibles en solution de repli.
- **Support :** `support@kusart.com` · [CGU](https://kusart.com/terms) · [Confidentialité](https://kusart.com/privacy)
- **Filigrane et visibilité :** les résultats créés via MCP reçoivent par défaut le filigrane Kusart et, avec OAuth, sont aussi publics par défaut (ils peuvent apparaître dans la communauté Kusart). Les deux suivent les réglages du compte, les mêmes que sur le site ; les membres ainsi que les comptes disposant d'un solde de pack de crédits peuvent retirer le filigrane ou garder leurs résultats privés (`set_watermark` / `set_visibility`), tandis que `set_copy_protection` est disponible pour tous les comptes ; `get_my_settings` indique ce qui s'appliquera. Avec une clé API, `is_public` et `copy_protection` suivent uniquement la requête ; les appels directs à l'API REST (hors MCP) n'ont un filigrane qu'avec `watermark: true`.

## Licence

[MIT](../LICENSE)
