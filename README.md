# 🔷 Frism — AI-Powered LaTeX Editor

<div align="center">

![Frism Editor](screenshots/og-image.png)

**Write Better. Publish Faster.**

AI-enhanced LaTeX editing with world-class CJK support for researchers, academics, and scientists.

[![Live Demo](https://img.shields.io/badge/Demo-frism.pixelraft.com-6366f1?style=for-the-badge&logo=google-chrome&logoColor=white)](https://frism.pixelraft.com)
[![Demo Video](https://img.shields.io/badge/Video-Watch%20Demo-red?style=for-the-badge&logo=vimeo&logoColor=white)](https://vimeo.com/1162302026?share=copy&fl=sv&fe=ci)

</div>

---

## 🎯 The Problem

Academic writing in LaTeX is powerful but painful:

- **Steep learning curve** — Complex syntax discourages new researchers
- **CJK nightmare** — Chinese/Japanese/Korean fonts are notoriously hard to configure
- **No AI assistance** — Unlike modern writing tools, LaTeX editors lack intelligent help
- **Overleaf limitations** — Expensive premium features, slow compilation, limited free tier

## 💡 Our Solution

**Frism** is a free, AI-powered LaTeX editor built specifically for researchers who need:

- **Instant AI help** — Ask questions, generate TikZ diagrams, search arXiv papers
- **Zero-config CJK** — 6+ Chinese fonts pre-installed, Japanese/Korean ready
- **Real-time preview** — See your PDF update as you type
- **Multiple compilers** — Switch between XeLaTeX, LuaLaTeX, pdfLaTeX with one click

---

## 🚀 Key Features

### 🤖 AI Document Assistant

Chat with your document. Get instant help with:

- LaTeX syntax and debugging
- TikZ/PGF diagram generation
- arXiv paper search and citation
- Grammar and style suggestions
- Automatic Beamer presentations

### ⚡ Real-time Compilation

- See your PDF instantly as you edit
- Multiple LaTeX engines supported
- Smart error highlighting

### 🌏 Best-in-Class CJK Support

- **6 Chinese fonts** pre-installed (Fandol, Source Han)
- **Japanese** (Noto Sans JP) ready
- **Korean** (Noto Sans KR) ready
- No font configuration needed

### 🔐 Cloud Projects

- Magic link authentication (passwordless)
- Projects sync across devices
- Secure and private

---

## 🏗️ Architecture

```mermaid
graph TB
    subgraph "Frontend"
        UI[HTML5 + Vanilla JS]
        ACE[Ace Editor]
        PDF[PDF.js Viewer]
    end

    subgraph "Backend API"
        FastAPI[FastAPI Server]
        AI[AI Engine]
        TEX[TeX Compiler]
    end

    subgraph "Services"
        LLM[Gemini 3 Flash API]
        DB[(MongoDB)]
        AUTH[Magic Link Auth]
    end

    UI --> FastAPI
    ACE --> UI
    PDF --> UI
    FastAPI --> AI
    FastAPI --> TEX
    AI --> LLM
    FastAPI --> DB
    FastAPI --> AUTH
```

### Tech Stack

| Layer         | Technology                                    |
| ------------- | --------------------------------------------- | --- |
| **Frontend**  | HTML5, Vanilla JavaScript, Ace Editor, PDF.js |
| **Backend**   | Python FastAPI                                |
| **AI Engine** | Google Gemini 3 Flash                         |     |
| **Rendering** | TeX Live (XeLaTeX, LuaLaTeX, pdfLaTeX)        |
| **Database**  | MongoDB                                       |
| **Auth**      | Magic Link (Resend Email API)                 |
| **Hosting**   | Google Cloud Run                              |

---

## 📸 Screenshots

### Editor Interface

![Editor View](screenshots/editor-view.png)

_Split-pane interface with code editor (left) and live PDF preview (right)_

---

## 🎬 Demo Video

Watch Frism in action:

[![Watch Demo](https://img.shields.io/badge/▶_Watch_Demo-Vimeo-1ab7ea?style=for-the-badge&logo=vimeo)](https://vimeo.com/1162302026?share=copy&fl=sv&fe=ci)

---

## 🌐 Internationalization

Frism supports 4 languages out of the box:

- 🇺🇸 English
- 🇨🇳 简体中文 (Simplified Chinese)
- 🇯🇵 日本語 (Japanese)
- 🇰🇷 한국어 (Korean)

---

## 📂 Repository Structure

```
frism-showcase/
├── README.md              # This file
├── docs/
│   ├── ARCHITECTURE.md    # Detailed system architecture
│   └── FEATURES.md        # Feature documentation
├── frontend/              # Frontend source code
│   └── (HTML/CSS/JS)
└── screenshots/           # Product screenshots
```

---

## ⚠️ Closed-Source Notice

> **Note**: Due to the proprietary nature of this startup product, the core backend agent logic, AI orchestration, and API implementations are closed-source.
>
> This repository contains:
>
> - ✅ Product documentation and architecture overview
> - ✅ Frontend demo code
> - ✅ Screenshots and demo materials
>
> This repository does NOT contain:
>
> - ❌ Backend Python source code
> - ❌ AI prompt engineering logic
> - ❌ Database schemas
> - ❌ Deployment configurations

For business inquiries, partnership opportunities, or technical collaborations, please contact: **business@pixelraft.com**

---

## 🏢 About PixelRaft

**PixelRaft** is building intelligent tools for creative professionals. Frism is our first product in the academic writing space, combining cutting-edge AI with traditional typesetting power.

- 🌐 Website: [pixelraft.com](https://pixelraft.com)
- 📧 Contact: business@pixelraft.com
- 🎯 Product: [frism.pixelraft.com](https://frism.pixelraft.com)

---

## 📄 License

This showcase repository is provided for demonstration purposes only.

**© 2026 PixelRaft. All rights reserved.**

---

<div align="center">

**Made with ❤️ by [PixelRaft](https://pixelraft.com)**

</div>
