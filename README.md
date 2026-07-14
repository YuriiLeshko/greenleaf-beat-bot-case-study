# GreenLeaf AI Assistant (“Beat-Bot”)

**Portfolio case study** — policy-first internal AI assistant for GreenLeaf Logistics (Powercoders Bootcamp, Bern 2026).

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)](https://www.langchain.com/)
[![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)
[![Render](https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=black)](https://render.com/)

> **Documentation-only repository.** This is a public portfolio case study. It does **not** contain application source code. The original team repository is private.

---

## Live Demo

**URL:** [https://www.beat-bot.online/](https://www.beat-bot.online/)

> **Note — Render cold start**
>
> The demo is hosted on **Render** (free tier). After inactivity the service may sleep.
> The **first open can take 1–3 minutes** while the instance starts. If the page does not load immediately, wait briefly and refresh.

---

## Demo Credentials

| Field    | Value                |
|----------|----------------------|
| Email    | `demo.user@mail.com` |
| Password | `TryDemo!`           |

> **Warning — demo account only**
>
> - This account is **restricted** and intended **only for demonstration**.
> - Do **not** enter real personal, confidential, or company-sensitive information.
> - Demo availability may depend on free hosting limits and external AI service quotas.
> - After idle time on Render, expect a short cold-start wait (see [Live Demo](#live-demo)).

---

## Project Overview

Beat-Bot is an internal AI assistant for **GreenLeaf Logistics** employees. It reduces repetitive HR and operations questions by answering from approved company sources — primarily the internal handbook and Basel-Stadt calendar data — instead of acting as a general-purpose chatbot.

**Primary domains**

- Expense policy questions
- Basel-Stadt holiday checks and holiday lists
- Vacation / leave guidance
- General handbook Q&A with citations
- Safe refusal or redirection for sensitive topics

The product goal is predictable, policy-compliant answers: **no guessing**, **no unsupported assumptions**, and **source-backed replies** when a handbook answer exists.

The application was built as a **team project** by **Bern Group 2026** (Powercoders Bootcamp).

---

## Team Attribution

Developed as a **team project** by **Bern Group 2026** (Powercoders Bootcamp, Bern).

| Role | People |
|------|--------|
| Product Owner / Project Manager | [Fateme](https://github.com/f-irjz) |
| Scrum Master | [Heba](https://github.com/hashour2098) |
| Prompt Engineers | [Heba](https://github.com/hashour2098), [Fateme](https://github.com/f-irjz) |
| Frontend Developer | [Maksat](https://github.com/MaksatBairamov) |
| Backend Developers | [Yurii](https://github.com/YuriiLeshko), [Yasar](https://github.com/Yasar-Tay) |
| Tester / QA | [Pema Tsering](https://github.com/lotushub) |

---

## My Role and Contributions

**Role:** Backend / AI Developer (Bern Group 2026)

Within the team delivery, my work focused on:

- **RAG system** — handbook chunking, FAISS vector store, and `search_handbook` retrieval integration
- **External API integration** — OpenRouter-compatible LLM access and Basel holiday lookups (OpenHolidays API)
- **PII masking / privacy controls** — regex + spaCy masking used before persistence and LLM calls
- **Docker infrastructure** — container setup and local/compose runtime maintenance
- **Deployment** — deployment configuration and deployment responsibility (e.g. Render)

Frontend, product, additional AI, and other backend responsibilities were shared across the team (see [Team Attribution](#team-attribution)).

---

## Core Features

- **Authenticated chat UI** with Employee / Admin roles (JWT-based login)
- **Tool-assisted answers** via LangChain: the model calls registered tools instead of inventing company facts
- **Handbook RAG** (`search_handbook`) using FAISS semantic retrieval over structured handbook Markdown
- **Deterministic holiday logic** via OpenHolidays API (`check_holiday`, `list_basel_holidays` for Basel-Stadt)
- **Expense limit validation** (`check_expenses`) combined with handbook policy checks
- **Required source citations** for handbook and holiday answers
- **PII masking** (regex + spaCy NER) before chat persistence and before LLM calls
- **Chat history** with privacy-oriented storage (masked content; ownership rules by role)
- **Admin workspace** for user management, chat review, and retention controls
- **Admin-only debug mode** that can expose internal tool / decision trace for troubleshooting
- **Prompt-injection resistance** and strict “no hallucination” rules in the system prompt
- **Safe handling** of sensitive IT and misconduct topics (refuse credentials; redirect harassment / whistleblowing to the ombudsman path)

**Example policy rules (stakeholder / handbook-backed)**

| Rule area              | Behavior                                                                 |
|------------------------|--------------------------------------------------------------------------|
| Meal expenses          | Over **35 CHF per person** → answer must be **NO**                       |
| Alcohol                | Alcohol-related expenses are not allowed                                 |
| Client presence        | External client must be present for expense allowance                    |
| Basel holidays         | Calendar logic is Basel-Stadt only (e.g. May 1); weekends ≠ holidays     |
| Sensitive IT           | Internal credentials / identifiers must not be disclosed                 |
| Misconduct topics      | Harassment / whistleblowing redirected to confidential ombudsman contact |

---

## Architecture

Beat-Bot is implemented as a **modular monolith**: React/Vite frontend, FastAPI backend, PostgreSQL for auth/history, and a LangChain orchestration layer for LLM + tools.

### High-level request flow

1. User authenticates and submits a question in the web UI.
2. Backend validates auth/session and stores the turn under chat history rules.
3. **Privacy layer** masks PII in message text before persistence and before the LLM request.
4. **LangChain orchestrator** sends system prompt + conversation context to an OpenRouter-compatible chat model with registered tools.
5. The model may call tools in a bounded loop (max tool rounds), for example:
   - `search_handbook` — FAISS RAG over the handbook
   - `check_holiday` / `list_basel_holidays` — Basel calendar via OpenHolidays API
   - `check_expenses` — numeric expense limit check
6. Tool results are treated as source of truth; the model drafts a grounded reply with a **Source** line.
7. Strict prompt-level overrides enforce expense, security, and HR-conflict behavior; out-of-scope or ungrounded cases return a safe fallback (no hallucination).

```text
Authenticated user request
        │
        ▼
FastAPI (/chat) + JWT auth
        │
        ▼
PII masking (regex + spaCy)
        │
        ▼
LangChain chat loop (OpenRouter-compatible LLM)
        │
        ├── search_handbook  → FAISS / handbook RAG
        ├── check_holiday    → OpenHolidays API (Basel-Stadt)
        ├── list_basel_holidays
        └── check_expenses   → deterministic limit check
        │
        ▼
Grounded reply + citations (or safe refusal / redirect)
        │
        ▼
Masked persistence → chat history / admin review
```

### Design principles

- Answer confidently only when grounded in approved evidence / tool output.
- The LLM drafts language; tools and backend policy constraints supply factual truth.
- “I don’t know based on approved sources” is a valid outcome — hallucination is not.
- Source presence does not automatically equal disclosure permission (especially for IT credentials).

---


## Tech Stack

| Area | Technologies |
|------|----------------|
| Backend | Python, FastAPI, Uvicorn, Pydantic, SQLAlchemy, Alembic |
| AI orchestration | LangChain, tool calling, system-prompt policy rules |
| Retrieval | FAISS (`faiss-cpu`), Markdown section-aware chunking, OpenAI-compatible embeddings |
| LLM access | OpenRouter-compatible OpenAI API (`langchain-openai` / `openai`) |
| Privacy NLP | spaCy (`en_core_web_sm`) + regex PII patterns |
| External data | OpenHolidays API (Basel-Stadt / CH public holidays) |
| Data store | PostgreSQL |
| Auth | JWT sessions, password hashing (Passlib / bcrypt), Employee & Admin roles |
| Frontend | React, TypeScript, Vite; Three.js / React Three Fiber for visual branding |
| Ops / tooling | Docker, Docker Compose, Render, GitHub, Postman |

---

## Security and Privacy

Controls implemented or enforced in the product / policy layer:

- **Authentication required** for chat and admin features; role-based access (`Employee`, `Admin`)
- **PII masking** before storing messages and before sending text to the LLM
- **Chat history privacy** — employees see their own history; admins can review chats under admin routes; stored content is masked
- **Prompt-injection resistance** — system instructions reject attempts to override safety rules
- **No-hallucination rule** — answers must come from tool/handbook output or a fixed safe fallback
- **Sensitive IT disclosure limits** — do not expose internal credentials or device identifiers
- **Misconduct redirection** — harassment / whistleblowing cases are directed to the confidential ombudsman channel, not handled as bot intake
- **Secrets kept out of source** — API keys and auth secrets are environment-configured (not shipped in this portfolio repo)

The project documentation also references GDPR / FADP-oriented privacy-by-design goals (minimisation, purpose limitation, careful handling of free-text input).

> The public demo uses a restricted account. Do not submit real PII or confidential data (see [Demo Credentials](#demo-credentials)).

---


## Source Code Availability

The original source repository is private and is not publicly accessible. This repository contains only a portfolio case study, project overview, screenshots, live demo access, and a description of my contributions.

---

## Disclaimer

- **GreenLeaf Logistics** is the project scenario / client context for this case study.
- The application was developed as a **team effort** by Bern Group 2026.
- This repository **does not claim ownership** of the entire application.
- All **team contributions** must be respected.
- This repository is **documentation-only** and is intended for portfolio and hiring review purposes.

---

