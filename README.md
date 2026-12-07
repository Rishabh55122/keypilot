<div align="center">

# KeyPilot

**Your AI API playground.**
*Connect. Test. Chat. Validate.*

[![Zero Dependencies](https://img.shields.io/badge/dependencies-none-35e07d?style=flat-square)](#tech-stack)
[![OpenAI Compatible](https://img.shields.io/badge/API-OpenAI--Compatible-10b981?style=flat-square)](#api-compatibility)
[![Vanilla JS](https://img.shields.io/badge/built%20with-HTML%20%7C%20CSS%20%7C%20JS-0f172a?style=flat-square)](#tech-stack)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Rishabh55122%2Fkeypilot-181717?style=flat-square&logo=github)](https://github.com/Rishabh55122/keypilot)

A lightweight, single-file browser playground for testing API keys, inspecting model responses, and chatting with LLMs through any **OpenAI-compatible Chat Completions API** — no framework, build step, or backend required.

[Quick Start](#quick-start) · [Features](#features) · [Supported Providers](#supported-providers) · [Security](#security--privacy) · [Troubleshooting](#troubleshooting)

</div>

---

## Features

- **One-Click Provider Presets** — Instantly fill base URLs and default models for **OpenAI**, **Gemini**, **Groq**, and **Together AI**, or enter any custom OpenAI-compatible endpoint.
- **Connection Tester** — Verify your API key and endpoint with a single click and view HTTP status codes, provider errors, and the responding model.
- **Model Detection System** — Automatically detects the actual model returned by the provider (`data.model` or response headers), displaying a compact name in the header status pill and the full model ID above every assistant reply.
- **File & Image Uploads** — Attach images (sent in Vision `image_url` format) and text/code/JSON/CSV/Markdown files via the paperclip button, drag-and-drop, or clipboard paste.
- **Saved Setups** — Save frequently used provider URLs and model names locally in `localStorage` for quick switching (API keys are never saved).
- **Live Request Logs** — Inspect session requests with HTTP status badges, endpoints, detected models, and response latency in milliseconds.
- **Customizable Settings** — Adjust `temperature` (`0.0`–`2.0`), set an optional `system` prompt, and switch between the signature **Dark Emerald** theme and **Light** mode.

---

## Supported Providers

Enter the provider base URL (KeyPilot automatically appends `/chat/completions`) or paste a full Chat Completions endpoint.

| Provider | Example Base URL | Example Model |
|---|---|---|
| **OpenAI** | `https://api.openai.com/v1` | `gpt-4o-mini` |
| **Gemini** | `https://generativelanguage.googleapis.com/v1beta/openai/` | `gemini-3.5-flash-lite` |
| **Groq** | `https://api.groq.com/openai/v1` | `openai/gpt-oss-120b` |
| **Together AI** | `https://api.together.xyz/v1` | `meta-llama/Llama-3.3-70B-Instruct-Turbo` |
| **OpenRouter / Custom** | `https://openrouter.ai/api/v1` | Any supported model ID |

> [!NOTE]
> Model availability and endpoint URLs vary by provider account. If a request fails, verify that your provider supports the OpenAI-compatible `/chat/completions` format.

> Anthropic is intentionally not a preset: its native API uses its own Messages format, not OpenAI-compatible `/chat/completions`, so it will not work with this tool directly. Use an OpenAI-compatible proxy if you need Claude here.

---

## Quick Start

### Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/Rishabh55122/keypilot.git
   cd keypilot
   ```
2. Open `index.html` directly in any modern browser — or serve it locally:
   ```bash
   python -m http.server 8000
   ```
   Then open <http://localhost:8000>.
3. Choose a **Provider Preset** (or enter a custom URL), set your **Model Name**, paste your **API Key**, and click **Test Connection**.


---

## API Compatibility

KeyPilot sends standard OpenAI-compatible Chat Completions requests directly from your browser:

- **Method:** `POST`
- **Endpoint:** `<provider-base-url>/chat/completions`
- **Headers:** `Authorization: Bearer YOUR_API_KEY` and `Content-Type: application/json`
- **Body:** `model`, `messages` (text or multimodal `image_url` blocks), and `temperature`
- **Expected Response:** Text at `choices[0].message.content` (and optional `model` field for model detection)

---

## Security & Privacy

- **In-Memory Keys Only:** Your API key is held strictly in page memory and is never written to `localStorage` or cookies.
- **Direct Browser Requests:** Requests go directly from your browser to the configured provider URL.
- **CORS Notice:** Some providers block direct browser-origin requests via CORS; for those endpoints, use a trusted backend proxy rather than disabling browser security.
- **Shared Devices:** Avoid entering sensitive API keys on shared or untrusted computers.

---

## Troubleshooting

| Error | What to Check |
|---|---|
| `401 Unauthorized` | Verify that your API key is valid and active. |
| `402` / Insufficient Balance | Check your provider billing, credits, or quota. |
| `403 Forbidden` | Confirm model access and account permissions. |
| `404 Not Found` | Check the provider URL, `/chat/completions` path, and model ID. |
| `429 Too Many Requests` | You have hit a rate limit or quota threshold. |
| `CORS` or Network Error | The provider may block browser-origin requests; use a proxy if needed. |
| Missing Response Text | Ensure the provider returns `choices[0].message.content`. |

---

## Project Structure

```text
keypilot/
├── index.html   # Complete single-file application (UI, styles, and logic)
└── README.md    # Documentation
```

## Tech Stack

- **HTML5** & **CSS3** (Custom properties, CSS Grid, Flexbox, responsive layout)
- **Vanilla JavaScript** (Fetch API, FileReader API, `localStorage`)
- **Zero external build tools or runtime dependencies**
