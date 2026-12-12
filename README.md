<div align="center">

# ✳ SmartBrain AI

### One workspace. A hundred ways to think.

**Chat, write, translate, summarize, brainstorm, and build — with your AI provider of choice.**

<p>
  <img src="https://img.shields.io/badge/AI%20workspace-SmartBrain-8b78f5?style=for-the-badge&labelColor=171c27" alt="SmartBrain AI workspace">
  <img src="https://img.shields.io/badge/Setup-no%20build%20required-65cda5?style=for-the-badge&labelColor=171c27" alt="No build required">
  <img src="https://img.shields.io/badge/Interface-responsive-84aaff?style=for-the-badge&labelColor=171c27" alt="Responsive interface">
</p>

<br>

![SmartBrain AI interface preview](assets/smartbrain-preview.png)

<br>

[Get started](#-get-started) · [Explore features](#-one-workspace-six-modes) · [Configure a provider](#-connect-your-ai-provider) · [Privacy](#-your-key-your-choice)

</div>

<br>

## The idea

SmartBrain AI is a lightweight, browser-based AI workspace. Switch between focused tools without switching apps, attach text files for context, and keep recent conversations close at hand.

It uses the **OpenAI-compatible Chat Completions API**. Bring a compatible provider and model; there is no account system or server to install.

## ✨ One workspace, six modes

| Mode | Ready for |
|:--|:--|
| **◉ AI chat** | Questions, explanations, and everyday problem-solving |
| **▤ Summarize** | Turning long notes or documents into clear takeaways |
| **✎ Writing assistant** | Drafting, editing, and adjusting tone |
| **文 Translate** | Translating while keeping the original meaning and voice |
| **⌘ Code assistant** | Exploring code, debugging, and building features |
| **✧ Brainstorm** | Generating and shaping fresh ideas |

### Built for the flow of work

- Attach `.txt`, `.md`, `.csv`, `.json`, `.html`, and common source-code files.
- Copy a response or regenerate it with one click.
- Reopen recent conversations saved in your browser.
- Use the responsive dark interface on desktop or mobile.
- Connect an OpenAI-compatible endpoint and choose a model in Settings.

## 🚀 Get started

### Option A — open it directly

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Open **Settings** and [connect an AI provider](#-connect-your-ai-provider).

### Option B — run a local web server

From the project folder, run:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) and select **Settings**.

No build command, package install, or framework setup is needed.

## 🔌 Connect your AI provider

In **Settings**, enter:

1. **API base URL** — the provider's OpenAI-compatible API root.
2. **API key** — your own key from that provider.
3. **Model** — a model available to your account.

Select **Test connection**, then **Save settings**. The OpenAI URL is prefilled; custom OpenAI-compatible endpoints are supported too. The endpoint must allow browser CORS requests and implement `POST /chat/completions`.

> SmartBrain AI does not include or issue API keys. Provider access and usage charges are managed by your provider.

## 🔐 Your key, your choice

Requests are sent directly from your browser to the API endpoint you configure. If **Remember API key on this device** is checked, the key is saved in that browser's local storage. If unchecked, it is kept for the current browser session only. Conversation history is saved locally in the browser as well.

For a public or shared deployment, use a server-side proxy and follow your provider's key-handling guidance. Never commit a real API key to a repository.

## 🧭 Project map

```text
smartbrain-ai/
├── assets/
│   └── smartbrain-preview.png   # Screenshot shown above
├── index.html                   # App structure and settings dialog
├── styles.css                   # Responsive dark interface
├── app.js                       # Tools, provider calls, and local history
└── README.md
```

## 🛠 Built with

**HTML · CSS · Vanilla JavaScript · OpenAI-compatible Chat Completions API**

## 💬 A note on AI output

AI responses can be inaccurate or incomplete. Review important information and verify code before using it in production.

<div align="center">

---

**Think bigger. Get it done.**

</div>
