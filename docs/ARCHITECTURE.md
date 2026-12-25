# NOVARA AI — Architecture

## Phase 1 (this repository, live)

Single-page, mobile-first web app (`index.html`, no build step).
State lives in browser `localStorage` (`novara_v1`): user profile, preferred
model, projects, files, chats, memory notes, settings. Every number shown in
the Admin Dashboard is computed from that real local state.

Rules honoured in Phase 1:

- No API keys or secrets in frontend code, ever.
- No fake functionality: unimplemented modules are labelled **Coming Soon**,
  the chat states plainly that the AI backend is not connected yet, and the
  account is labelled a **local demo**.
- User data never leaves the device; export/import is a user-controlled JSON file.

## Phase 2 — modular backend (extension points)

Versioned API (`/api/v1/...`) behind real authentication and role-based
permissions (owner / admin / user), per-user data isolation, PostgreSQL for
users/projects/conversations/memory, object storage for files. Provider
credentials live only in server-side environment configuration.

Independently replaceable services, each behind a clean interface:

| Service | Responsibility |
| --- | --- |
| AI Model Router | Gemini + OpenRouter adapters, capability registry, fallback, streaming, usage/cost tracking |
| File Management | Upload, versioning, per-user isolated storage |
| Project Analysis | Repository/file understanding for the coding agent |
| Coding Agent | Plan → edit → verify loop on workspace files |
| Background Job Manager | Queue for long-running tasks with status + cancellation |
| GitHub Integration | OAuth, repo select, branch/commit/PR with explicit approval |
| Browser Testing | Open/inspect/screenshot web apps to verify UI changes |
| Multi-Agent Orchestration | Planner, coder, debugger, QA agents on subtasks |
| Knowledge Base | Document parsing, embeddings, retrieval for chat |
| Sandboxed Execution | Isolated, permissioned, resource-limited task execution |

Cross-cutting: structured logging + audit trail, rate limits, secret
redaction, automated tests, database migrations, backups. Destructive or
publishing actions always require explicit user confirmation.

## Deployment

Phase 1: GitHub Pages (static). Phase 2 backend needs a small server/VPS;
the frontend stays static and talks to the versioned API.
