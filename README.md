# Flawed 2.0 🔥

> *An AI chat interface that embraces imperfection — beautifully.*

A fully functional, single-file AI chat application inspired by Claude.ai, powered by the Anthropic API. Dark, editorial, and unapologetically flawed.

![Flawed 2.0](https://img.shields.io/badge/version-2.0.0-c8714a?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-555250?style=flat-square)
![HTML](https://img.shields.io/badge/built_with-HTML%20%2F%20CSS%20%2F%20JS-e08a62?style=flat-square)
![API](https://img.shields.io/badge/powered_by-Anthropic_API-c8714a?style=flat-square)

---

## ✨ Features

- **Real AI Conversations** — Powered by `claude-sonnet-4-20250514` via the Anthropic API
- **Zero Dependencies** — Single `.html` file, no build step, no npm, no frameworks
- **Collapsible Sidebar** — Chat history, starred conversations, new chat
- **Model Selector** — Switch between Flawed Sonnet, Opus, and Haiku
- **6 Tone Modes** — Default · Formal · Casual · Creative · Technical · Witty
- **File Attachment** — Attach and reference files in conversation
- **Rich Markdown Rendering** — Bold, italic, headers, code blocks with copy button, lists, tables, blockquotes
- **Message Actions** — Copy, Edit, 👍 / 👎 feedback, Retry last response
- **Live Settings Panel** — Theme switcher, 5 accent colors (live preview), auto-scroll, char counter
- **Share Button** — Copies a shareable link to clipboard
- **Toast Notifications** — Feedback for every user action
- **Tool Toggles** — Search, Think, and Code mode pills

---

## 🚀 Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/your-username/flawed-2.git
cd flawed-2
```

### 2. Get an Anthropic API Key

Sign up at [console.anthropic.com](https://console.anthropic.com) and create an API key.

### 3. Add your API key

Open `flawed2.html` and find the fetch call inside the `fetchResponse()` function. Add your key to the headers:

```js
headers: {
  'Content-Type': 'application/json',
  'x-api-key': 'YOUR_API_KEY_HERE',
  'anthropic-version': '2023-06-01'
},
```

> ⚠️ **Never commit your API key to a public repo.** Use environment variables or a backend proxy for production deployments.

### 4. Open in browser

```bash
open flawed2.html
```

Or just double-click the file. No server required.

---

## 🗂️ Project Structure

```
flawed-2/
├── flawed2.html      # The entire application — HTML + CSS + JS in one file
└── README.md         # You are here
```

---

## 🎨 Customization

### Accent Color
Open Settings (sidebar footer) → pick one of 5 accent colors. Changes apply live.

### Tone Modes
Click the tone pill in the input bar to cycle through:

| Mode | Description |
|------|-------------|
| 🌐 Default | Balanced and helpful |
| 📝 Formal | Professional and structured |
| 😄 Casual | Friendly, like texting a smart friend |
| 🎨 Creative | Imaginative and expressive |
| 🔬 Technical | Precise and depth-first |
| 😏 Witty | Clever with light humour |

### System Prompt
Edit the `SYSTEM` constant near the top of the `<script>` block to change the AI's personality:

```js
const SYSTEM = `You are Flawed 2.0, a warm, witty, and honest AI assistant...`;
```

### Model
Change the model inside `fetchResponse()`:

```js
model: 'claude-opus-4-20250514',   // Most capable
model: 'claude-sonnet-4-20250514', // Default — smart & balanced
model: 'claude-haiku-4-5-20251001', // Fastest & cheapest
```

---

## 🔒 Security Notes

- This project calls the Anthropic API directly from the browser (client-side).
- This is fine for **local / personal use**, but exposes your API key if deployed publicly.
- For a production deployment, build a thin backend proxy that holds the key server-side.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| UI | Vanilla HTML5 + CSS3 |
| Logic | Vanilla JavaScript (ES2022) |
| Fonts | DM Serif Display · DM Sans · JetBrains Mono (Google Fonts) |
| AI | Anthropic Messages API |
| Bundler | None — it's just a file |

---

## 📸 Screenshots

> Coming soon — contributions welcome!

---

## 🤝 Contributing

1. Fork the repo
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add some amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 📄 License

MIT © 2025 — do whatever you want, just don't blame us when it's flawed.

---

## 🙏 Acknowledgements

- Inspired by [Claude.ai](https://claude.ai) by Anthropic
- Fonts by [Google Fonts](https://fonts.google.com)
- Built with love and a healthy appreciation for imperfection

---

<p align="center">
  Made with ❤️ and a few bugs · <strong>Flawed 2.0</strong>
</p>
