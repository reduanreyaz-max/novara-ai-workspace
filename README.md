# NextGen AI — Avatar Command

Premium mobile-first AI workspace: neon green/cyan HUD, particle avatar core,
voice companion home and a floating ghost assistant (inside the website only).

**Live site:** https://reduanreyaz-max.github.io/novara-ai-workspace/

## What really works now

- **Real-time AI chat** via OpenRouter with the user's own API key.
  Settings → OpenRouter API Key: paste key, Save, Test connection.
  The key is stored **only in that browser** (`localStorage`), never committed,
  never included in backup exports. Replies stream token-by-token; Stop button included.
- **Model selector** — OpenRouter Auto / Free / Gemini 2.5 Flash / Pro /
  DeepSeek V3 Free, plus a custom model ID field.
- **Voice companion** — mic button (bottom center) uses the Web Speech API
  (Bengali/English) where the browser supports it; spoken-reply (TTS) toggle, Male/Female voice preset buttons
  (female prefers a female-named device voice, otherwise raises pitch;
  the site can only use voices already on the device/browser).
- **Archer-style home** — transcript panel (last You/Nova), Memory/Chat/Soul/
  Settings side nodes connected to the particle core, READY/LISTENING/
  THINKING/SPEAKING state pill with Stop button, editable Today Tasks
  (local), Today Headlines links opening Google News (no fake headlines).
- **Home HUD** — particle sphere, greeting + live date/time, real local stats
  (model, key status, projects, files, chats), weather card (Open-Meteo,
  location with permission, Dhaka fallback), Screen / Memories / Language tiles,
  Planner / Coder / Research / QA prompt presets.
- **Connect Center** — TikTok, Gmail, Messenger, WhatsApp, YouTube, GitHub cards
  with honest `Not connected` / `Setup required` status and setup guides.
  Each needs official OAuth/backend and user approval before any sending,
  posting or repo change. Nothing is fake-connected.
- **Workspace** — projects, file explorer, code editor (line numbers, auto-save,
  import/download), conversation history, memory notes, admin dashboard with
  real local counts, settings, JSON backup export/import, erase local data.
- **Bottom nav** — Home · Chat · Mic · Settings · Updates.

## Honest limits

- The website **cannot control the phone or TikTok**; the ghost assistant
  helps only inside this website.
- Voice input depends on browser support (Chrome recommended).
- Account sync, server backend and Connect Center OAuth integrations are
  Coming Soon — clearly labelled, no fake buttons.

## Run locally

Open `index.html` in any browser, or `python3 -m http.server 8000`.

## Deploy

GitHub Pages from `main` branch root.

## App icon / logo (for APK build)
The NextGen AI winged-emblem logo (AI circuit glow) is embedded in this repo — no separate logo needed at APK build time:
- `assets/nextgen-logo.svg` — favicon, apple-touch-icon and PWA manifest icon
- `assets.js` — `window.NextGen_ASSETS.logo` (512px WebP data URI of the winged-emblem AI-circuit logo) used in the header, plus the three selectable Nova characters
- `manifest.webmanifest` — PWA name/icons/theme for WebView/TWA wrapping
Developer: use `assets/nextgen-logo.svg` (or the logo data URI in `assets.js`) as the launcher icon source.

## Logo options & adaptive icon (APK)
Settings lets each user pick the logo: **color** (neon), **white** (white emblem
on black) or **black** (black emblem on white) — choice saved on device.
Files: `assets/nextgen-logo.svg`, `assets/logo-white.svg`, `assets/logo-black.svg`
(PNG versions alongside for the APK developer).

Android adaptive icon (safe padding built in — emblem stays inside the
264/432 safe zone, so circle/squircle/box launcher masks will not cut it):
- Foreground: `assets/icons/adaptive-foreground-color.svg` /
  `adaptive-foreground-white.svg` / `adaptive-foreground-black.svg`
  (PNG versions alongside, 432×432, transparent)
- Background: `assets/icons/adaptive-background-black.svg` or
  `adaptive-background-white.svg` (or a plain color in the adaptive-icon XML)
- PWA maskable icons: `assets/icons/maskable.svg`, `maskable-white.svg`
  (declared `purpose: maskable` in `manifest.webmanifest`; PNG 192/512 alongside)
