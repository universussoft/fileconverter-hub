# FileConverterHub

> A powerful, privacy-first file conversion toolkit that runs entirely in your browser — no servers, no uploads, no AI, no tracking.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/license-MIT-green?style=flat)

---

## ✨ Features

| Tool | What it does |
|---|---|
| 🖼️ **Image Converter** | Convert JPG ↔ PNG ↔ WEBP ↔ GIF, resize, compress |
| 📊 **Data Converter** | JSON ↔ CSV ↔ XML ↔ YAML (bidirectional) |
| 📝 **Text & Markup** | Markdown → HTML, HTML → Text, HTML → Markdown |
| 💻 **Code Tools** | Minify / Beautify JavaScript, CSS, HTML, JSON |
| 🔐 **Hash & Encode** | SHA-1/256/384/512, Base64, URL encode/decode |
| 🎨 **Color Converter** | HEX ↔ RGB ↔ HSL ↔ CMYK + palette generator |

---

## 🚀 Getting Started

No installation needed. It's a single HTML file.

```bash
# Option 1 — just open it
open FileConverterHub.html

# Option 2 — serve locally
npx serve .
# or
python -m http.server 8080
```

Then visit `http://localhost:8080/FileConverterHub.html`.

---

## 🔒 Privacy

Everything runs locally using native browser APIs:

- **Canvas API** — image conversion and resizing
- **WebCrypto API** — SHA hashing
- **FileReader API** — file loading
- **DOMParser** — XML parsing
- **btoa / atob** — Base64 encoding

No data is ever sent to any server. No cookies. No analytics.

---

## 🛠️ Tools in Detail

### 🖼️ Image Converter
- Convert between JPG, PNG, WEBP, GIF
- Resize to exact pixel dimensions with optional aspect ratio lock
- Compress JPEG with adjustable quality slider (shows % file size saved)

### 📊 Data Converter
- Paste or load a file (JSON, CSV, XML, YAML)
- Convert to any other format with a single click
- Swap input/output directions instantly
- Download the result as a file

### 📝 Text & Markup
- **Markdown → HTML**: Full parser (headings, bold, italic, code, tables, blockquotes, lists, links)
- **HTML → Text**: Strips all tags, extracts readable text
- **HTML → Markdown**: Converts common HTML elements back to Markdown syntax
- Live HTML preview for Markdown conversion

### 💻 Code Tools
- **JavaScript**: Minify (removes comments, collapses whitespace) or Beautify (re-indents)
- **CSS**: Minify or re-format with proper line breaks
- **HTML**: Minify (strips comments and whitespace) or Beautify (re-indents by tag level)
- **JSON**: Format with configurable indent (2, 4 spaces or tab) or minify; validates on parse

### 🔐 Hash & Encode
- **Hash Generator**: SHA-1, SHA-256, SHA-384, SHA-512 via native `crypto.subtle`
- **Base64**: Encode text → Base64 or decode Base64 → text; convert any file to a Base64 Data URI
- **URL Encode/Decode**: `encodeURIComponent` / `decodeURIComponent`

### 🎨 Color Converter
- Live color picker
- Sync between HEX, RGB, HSL, CMYK inputs — edit any, all update
- CSS variable output snippet
- Tonal palette generator (8 shades from 10% to 95% lightness)

---

## 🌍 Languages

Switch language from the top-right menu. Supported:

| Code | Language |
|---|---|
| `en` | English |
| `pt` | Português |
| `es` | Español |
| `fr` | Français |
| `de` | Deutsch |
| `zh` | 中文 |

All UI strings are defined in the `LANGS` object in the script — easy to extend.

---

## 💜 Supporting the Project

FileConverterHub is free forever. If it saves you time, consider a small contribution:

👉 **[Support via Stripe](https://buy.stripe.com/eVq00i49xemXgjJfVufIs00)** — pay what you want, no account needed.

---

## 📁 File Structure

```
FileConverterHub.html   ← entire app (HTML + CSS + JS, single file)
README.md               ← this file
```

---

## 🧩 Extending

To add a new language, append a new key to the `LANGS` object:

```js
LANGS['ja'] = {
  nav_home: 'ホーム',
  hero_title: 'すべてを変換',
  // ... all other keys
};
```

Then add a button in the `#lang-dropdown` div:

```html
<button onclick="setLang('ja')">🇯🇵 日本語</button>
```

---

## 📄 License

MIT — free to use, modify and distribute.

---

*Built with zero dependencies. Runs offline. Works everywhere.*
