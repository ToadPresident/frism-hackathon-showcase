# Frism System Architecture

## Overview

Frism is a cloud-native LaTeX editor designed for high availability and global access. The system follows a modular architecture separating concerns between frontend presentation, backend processing, and external services.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CLIENT (Browser)                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                 │
│  │  Ace Editor │  │  PDF.js     │  │  Split.js   │                 │
│  │  (LaTeX)    │  │  Viewer     │  │  Panels     │                 │
│  └─────────────┘  └─────────────┘  └─────────────┘                 │
└────────────────────────────┬────────────────────────────────────────┘
                             │ HTTPS
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    GOOGLE CLOUD RUN                                  │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    FastAPI Application                       │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        │   │
│  │  │  Auth   │  │  AI     │  │  LaTeX  │  │ Project │        │   │
│  │  │ Routes  │  │ Engine  │  │ Compile │  │ Manager │        │   │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    TeX Live Distribution                     │   │
│  │  • XeLaTeX  • LuaLaTeX  • pdfLaTeX  • CJK Fonts            │   │
│  └─────────────────────────────────────────────────────────────┘   │
└────────────────────────────┬────────────────────────────────────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
       ┌───────────┐  ┌───────────┐  ┌───────────┐
       │  MongoDB  │  │ Gemini 3 │  │  Resend   │
       │  Atlas    │  │  Flash   │  │  (Email)  │
       └───────────┘  └───────────┘  └───────────┘
```

---

## Component Details

### 1. Frontend Layer

The frontend is a single-page application built with vanilla technologies for maximum performance:

| Component        | Purpose                                     | Technology  |
| ---------------- | ------------------------------------------- | ----------- |
| **Ace Editor**   | Code editing with LaTeX syntax highlighting | Ace.js      |
| **PDF Viewer**   | Real-time PDF preview with zoom controls    | PDF.js      |
| **Split Panels** | Resizable editor/preview layout             | Split.js    |
| **i18n System**  | 4-language support (EN/ZH/JA/KO)            | Custom JSON |

### 2. Backend API

The FastAPI backend handles all business logic:

- **Authentication**: Magic link email login (passwordless)
- **Project Management**: CRUD operations for LaTeX projects
- **AI Engine**: Streaming chat with document context
- **Compilation**: LaTeX to PDF with multiple engine support

### 3. LaTeX Engine

Full TeX Live distribution containerized with:

- **XeLaTeX** (recommended for CJK)
- **LuaLaTeX** (modern alternative)
- **pdfLaTeX** (legacy support)
- **Pre-installed fonts**: Fandol, Source Han Sans, Noto CJK

### 4. External Services

| Service      | Provider              | Purpose                      |
| ------------ | --------------------- | ---------------------------- |
| **Database** | MongoDB Atlas         | Project storage, user data   |
| **LLM**      | Google Gemini 3 Flash | AI chat, document assistance |
| **Email**    | Resend                | Magic link authentication    |
| **Hosting**  | Google Cloud Run      | Serverless container hosting |

---

## Data Flow

### Compilation Flow

```
User Types LaTeX → Editor Change Event → Debounce (500ms) → API Request
                                                                  │
                                                                  ▼
PDF Displayed ← PDF.js Render ← PDF Binary ← XeLaTeX Compile ← Save .tex
```

### AI Chat Flow

```
User Question → API Request → Context Assembly → LLM Stream
                                                      │
    Update UI ← Parse SSE ← Stream Response ──────────┘
```

---

## Security Considerations

- **Authentication**: Token-based with HTTP-only cookies
- **API Keys**: Server-side only, never exposed to client
- **File Isolation**: Each compilation runs in isolated temp directory
- **Input Validation**: Strict sanitization of LaTeX input
- **CORS**: Configured for production domain only

---

## Scalability

Built on Google Cloud Run for automatic scaling:

- **Cold start**: ~2-3 seconds (due to TeX Live size)
- **Warm instances**: Instant response
- **Concurrent requests**: Handled by Cloud Run autoscaling
- **Memory**: 2GB per instance (required for TeX compilation)

---

## Deployment Architecture

```mermaid
graph LR
    subgraph "Internet"
        USER[Users]
    end

    subgraph "Google Cloud"
        LB[Cloud Load Balancer]
        CR1[Cloud Run Instance 1]
        CR2[Cloud Run Instance 2]
        CR3[Cloud Run Instance N]
    end

    USER --> LB
    LB --> CR1
    LB --> CR2
    LB --> CR3
```

---

**© 2026 PixelRaft. Architecture documentation for demonstration purposes.**
