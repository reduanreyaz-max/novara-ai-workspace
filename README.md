# NOVARA AI — Modular AI Workspace

Premium, mobile-first AI workspace (Jarvis-style Nova Core, deep purple / black / white glass theme).
Phase 1 foundation, built from Design 3 (Bento Dashboard).

**Live site:** https://reduanreyaz-max.github.io/novara-ai-workspace/

## Phase 1 — what really works now

Everything below runs in the browser and persists in `localStorage` on the user's device.
Nothing is uploaded anywhere, and no API keys exist in the frontend.

- **Home / Bento Dashboard** — animated Nova Core, quick actions, live workspace stats
- **AI Chat UI** — conversations saved locally with full history.
  ⚠️ The AI backend is **not connected yet**, so Nova honestly says so instead of faking answers.
- **Model Selector** — Gemini Flash / Gemini Pro / OpenRouter Auto / OpenRouter Free preference,
  clearly marked "BACKEND SOON"
- **Project Workspace** — create, rename, delete projects with progress
- **File Explorer + Code Editor** — create, import (text, ≤1 MB), edit with line numbers,
  auto-save, download real files, delete
- **Conversation History + Memory Notes** — search, reopen, delete
- **Admin Dashboard** — real local counts (projects, files, chats, storage), no invented numbers
- **Settings** — profile, language, auto-save, notifications preference,
  export/import JSON backup, erase local data
- **Auth UI** — local demo profile only, clearly labelled; no password leaves the device

## Coming soon (designed extension points, not fake buttons)

AI Model Router (Gemini + OpenRouter, server-side keys) · Coding Agent ·
GitHub Integration · Background Jobs · Browser Testing ·
Multi-Agent Orchestration · Account Sync · Knowledge Base

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Run locally

Open `index.html` in any browser, or:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

GitHub Pages via `.github/workflows/pages.yml` (push to `main` deploys automatically).
