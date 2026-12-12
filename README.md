# SmartBrain AI

SmartBrain AI is a responsive, browser-based AI workspace with chat, summarization, writing, translation, code help, brainstorming, text-file attachments, conversation history, and configurable OpenAI-compatible providers.

## Run it

Open `index.html` in a modern browser. For browsers that restrict local file requests, run a static server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Connect an AI provider

Open **Settings**, enter the provider's API base URL, API key, and model, then select **Test connection** and **Save settings**. OpenAI is prefilled. Custom endpoints must implement the OpenAI Chat Completions API at `/chat/completions` and allow browser CORS requests.

The app sends requests directly from the browser to that endpoint. When “Remember API key” is selected, the key is stored in this browser's local storage. Otherwise it is held only for the current page session. Avoid using a long-lived secret on a shared or untrusted device. For a public deployment, put provider credentials behind your own server-side proxy.

## Features

- Streaming-independent chat completions with conversational context
- Dedicated summarize, writing, translate, code, and brainstorm modes
- Attach readable text, Markdown, CSV, JSON, HTML, and source-code files
- Local conversation history and copy/regenerate response actions
- Provider URL, model, and key settings with a connection check
- Responsive dark interface with keyboard shortcuts and mobile layout

## Project files

- `index.html` — app interface
- `styles.css` — responsive visual design
- `app.js` — provider configuration, AI requests, tools, and local history

No build step or package installation is required.
