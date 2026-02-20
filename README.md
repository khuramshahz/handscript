# ✍️ handscript

> **Vibe coded into existence** — no frameworks, no build tools, just pure HTML/CSS/JS and good vibes.

![Vibe Coded](https://img.shields.io/badge/vibe%20coded-into%20existence-c8a84b?style=for-the-badge&logoColor=white)
![No Framework](https://img.shields.io/badge/framework-none-a07830?style=for-the-badge)
![Single File](https://img.shields.io/badge/size-one%20file-6b8e6b?style=for-the-badge)

---

## ✨ What is this?

**handscript** turns any text into beautiful handwriting on paper — right in your browser. Type something, pick a handwriting style, choose your paper, and watch it come to life across as many pages as you need. Export as PNG or PDF. That's it.

No accounts. No backend. No npm install. Just open and write.

---

## 🎯 Features

- **6 Handwriting Fonts** — Casual, Bubbly, Airy, Neat, Bold, Quirky
- **5 Paper Types** — Blank, Wide Lines, Narrow Lines, Grid, Dotted
- **7 Paper Colors** — Cream, White, Antique, Mint, Blue, Blush, Dark Night
- **Custom Ink Color** — any color you want
- **Adjustable Font Size** — 14px to 42px
- **Auto Multi-Page** — content overflows into new A4 pages automatically
- **Text sits ON the lines** — perfectly aligned, no tilt, no drift
- **Export as PNG** — high-resolution image per page
- **Export as PDF** — multi-page A4 PDF, ready to print or share
- **Zero dependencies** — pure vanilla HTML/CSS/JS, single file

---

## 🚀 Getting Started

No install needed. Just open the file:

```bash
git clone https://github.com/YOUR_USERNAME/handscript.git
cd handscript
open index.html   # macOS
# or just double-click index.html in your file explorer
```

That's it. It runs entirely in the browser.

---

## 📁 Project Structure

```
handscript/
└── index.html      # The whole app — everything lives here
└── README.md
```

---

## 🛠️ How It Works

- Text is measured on an offscreen `<canvas>` to calculate word wrapping
- Each page is a fixed A4-ratio `div` (794 × 1123 logical px)
- Rule lines are drawn as SVG inside each page — they scale perfectly with the container
- Text rows are sized via `ResizeObserver` so font size always matches the rendered page dimensions
- PDF export uses [jsPDF](https://github.com/parallax/jsPDF) + [html2canvas](https://html2canvas.hertzen.com/), loaded on demand

---

## 🎨 Handwriting Fonts Used

All fonts are loaded from Google Fonts:

| Font | Vibe |
|------|------|
| Caveat | Casual everyday |
| Indie Flower | Bubbly & fun |
| Shadows Into Light | Light & airy |
| Patrick Hand | Clean & neat |
| Kalam | Bold & expressive |
| Gochi Hand | Quirky & playful |

---

## 📜 License

MIT — do whatever you want with it.

---

<p align="center">
  Vibe coded into existence with ☕ and <a href="https://claude.ai">Claude</a>
</p>
