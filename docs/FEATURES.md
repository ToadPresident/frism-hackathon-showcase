# Frism Features

Comprehensive documentation of all Frism features and capabilities.

---

## 🤖 AI Document Assistant

### Conversational LaTeX Help

- **Natural language queries**: Ask "How do I make a table?" and get instant LaTeX code
- **Context-aware responses**: AI understands your current document
- **Streaming responses**: See answers appear in real-time

### Specialized Capabilities

| Feature               | Description                             |
| --------------------- | --------------------------------------- |
| **TikZ Generation**   | Describe a diagram, get TikZ code       |
| **arXiv Search**      | Find papers by topic directly in chat   |
| **Error Debugging**   | Paste compile errors, get fixes         |
| **Style Suggestions** | Improve academic writing quality        |
| **Beamer Conversion** | Transform document sections into slides |

### AI Thinking Budget

Users can configure AI response depth:

- **Quick** (4096 tokens): Fast answers for simple questions
- **Standard** (8192 tokens): Balanced for most needs
- **Deep** (16384 tokens): Complex reasoning tasks

---

## ⚡ Real-time LaTeX Compilation

### Multiple Engines

| Engine       | Best For                   | CJK Support      |
| ------------ | -------------------------- | ---------------- |
| **XeLaTeX**  | Chinese/Japanese documents | ⭐⭐⭐ Excellent |
| **LuaLaTeX** | Modern features, Unicode   | ⭐⭐⭐ Excellent |
| **pdfLaTeX** | Legacy documents           | ⭐ Limited       |

### Live Preview

- **Auto-compile**: Optional compile-on-type mode
- **Manual compile**: One-click compilation
- **Error panel**: Compilation logs with line numbers
- **Zoom controls**: 50% to 150% preview scaling

### PDF Navigation

- Page-by-page navigation
- Floating pagination controls
- Fit-to-width mode
- Multi-page scroll view

---

## 🌏 CJK Language Support

### Pre-installed Chinese Fonts

1. **Fandol** family (fangsong, heiti, kai, song)
2. **Source Han Sans** (simplified)
3. **Source Han Serif** (simplified)

### Zero-Configuration Setup

No need to manually configure fonts. Just write:

```latex
\documentclass{article}
\usepackage{xeCJK}
\setCJKmainfont{FandolSong}
\begin{document}
你好世界！
\end{document}
```

### Language Detection

- Auto-detect document language
- Suggest appropriate fonts
- Mixed-language support (English + CJK)

---

## 📁 Project Management

### File Tree

- **Multi-file projects**: main.tex, chapters, bibliography
- **Image support**: Upload PNG, JPG, PDF figures
- **Custom class files**: Support for .cls and .sty
- **Bibliography**: BibTeX (.bib) support

### File Operations

- Create new files
- Upload existing files
- Rename and delete
- Download project as ZIP

### Cloud Sync

- Projects stored securely in MongoDB
- Access from any device
- Automatic save on edit

---

## 🔐 Authentication

### Magic Link (Passwordless)

1. Enter your email
2. Click "Send Login Link"
3. Check your inbox
4. Click link to login instantly

### OAuth Providers (Coming Soon)

- Google
- Apple
- GitHub

### Guest Mode

- Try Frism without signup
- 5 AI uses included
- Projects stored locally
- Upgrade prompt after trial

---

## 🎨 Editor Features

### Ace Editor Integration

- **Syntax highlighting**: Full LaTeX support
- **Auto-completion**: Commands, environments
- **Bracket matching**: Never lose a `}`
- **Vim mode**: Optional for power users

### Toolbar Actions

| Button         | Action                      |
| -------------- | --------------------------- |
| Undo/Redo      | History navigation          |
| Compile        | Manual PDF generation       |
| Export PDF     | Download compiled document  |
| Export ZIP     | Download source files       |
| Proofread      | AI spelling/grammar check   |
| Check Packages | Detect missing dependencies |

### Document Outline

- Auto-generated from sections
- Click to navigate
- Updates in real-time

---

## 🌐 Internationalization (i18n)

### Supported Languages

| Code | Language | Status      |
| ---- | -------- | ----------- |
| `en` | English  | ✅ Complete |
| `zh` | 简体中文 | ✅ Complete |
| `ja` | 日本語   | ✅ Complete |
| `ko` | 한국어   | ✅ Complete |

### Language Switching

- Select from dropdown in UI
- Persists across sessions
- Affects all interface text

---

## 💝 Support & Donations

Frism offers a donation system:

- $3 — Buy us a coffee ☕
- $5 — Show appreciation 🙏
- $10 — Support development 💪
- $25 — Premium supporter 💎

Payments processed securely via Lemon Squeezy.

---

## ⚙️ Settings

### Editor Settings

- **Light/Dark mode**: Toggle theme
- **Auto-format**: Smart spacing after commands
- **Live compile**: Compile while typing
- **Vim mode**: Modal editing

### Coming Soon

- Custom font size
- Custom themes
- Keyboard shortcuts customization

---

**© 2026 PixelRaft. Feature documentation for demonstration purposes.**
