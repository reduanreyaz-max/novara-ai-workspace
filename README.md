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
- **3 selectable home designs** — Design 1 maroon glass, Design 2 emerald
  minimal, Design 3 purple bento (**default**). Pick from the home design
  pills or Settings → Interface; choice saved on device. Selecting a design
  also selects its matching Nova character; character can be changed after.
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

## Pilot Mode (future APK) — developer instructions
The website includes a **Pilot Mode** setup page (Settings → Pilot Mode) but
**cannot control the phone**. Do not claim otherwise. In the APK:
1. Implement an Android `AccessibilityService` (Kotlin) with a clear in-app
   explanation screen before sending the user to
   `Settings.ACTION_ACCESSIBILITY_SETTINGS`.
2. Planned actions only after explicit user confirmation per task: open app,
   click, type, scroll, back. Show the planned steps first ("হ্যাঁ, করুন").
3. Extra confirmation before sending messages, calls, payments, posting or
   deleting. Never read/type passwords, OTPs or PINs; stop on secure screens.
4. Always-visible floating STOP button; stop immediately on tap, on
   permission revoke, unexpected screen, or manual user interaction.
5. No silent/background automation, no bypassing app security, CAPTCHA or
   Play policy. Accessibility use must be disclosed in Play listing/Data
   safety if published. Test on a real device before claiming it works.

## ECC — Claude Code plugin (developer setup)
The site includes an **ECC Plugin** info/setup page (Settings → ECC).
ECC is an open-source plugin that strengthens Claude Code with skills,
agents, commands, hooks, memory and AgentShield security scanning. It
installs in the developer's Claude Code on a computer — it does **not**
run inside this website/APK.

**Official source only:** https://github.com/affaan-m/ECC
Third-party re-uploads / unofficial mirrors may contain malware (the
project's own warning). Install inside Claude Code:
```
/plugin marketplace add https://github.com/affaan-m/ECC
/plugin install ecc@ecc
```
Use one install method only; do not also run a full manual install.

## APK developer handoff (ZIP)
A full project ZIP is provided to the owner for the APK developer. It
contains `index.html`, `assets.js`, `manifest.webmanifest`, `assets/`
(logo white/black/color, adaptive + maskable icons, Nova characters),
`docs/` and this README. Wrap with WebView/TWA/Capacitor; use the
adaptive icon foreground/background in `assets/icons/` as the launcher
icon (safe padding included). Pilot Mode needs the AccessibilityService
described above. OpenRouter keys are user-entered in-app and stored only
on-device — never hard-code a key into the APK.
