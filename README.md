# Hi, I'm Rohit Singh

Independent developer building offline-capable Android & desktop apps, AI-powered reading tools, and real-time web apps.

[**Explore my portfolio**](https://rohit-singh-dev.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/rohit-singh-116256261/)

<p align="center">
  <a href="https://rohit-singh-dev.vercel.app/#project/murmur-desktop"><img src="showcase/murmur-desktop.webp" width="48%" alt="Murmur Desktop"></a>
  <a href="https://rohit-singh-dev.vercel.app/#project/folio-voice"><img src="showcase/folio-voice.webp" width="48%" alt="Folio Voice"></a>
  <a href="https://rohit-singh-dev.vercel.app/#project/ltpo165"><img src="showcase/ltpo165.webp" width="48%" alt="LTPO 165"></a>
  <a href="https://rohit-singh-dev.vercel.app/#project/termux-agent-sessions"><img src="showcase/termux-agent-sessions.webp" width="48%" alt="Termux Agent Sessions"></a>
  <a href="https://rohit-singh-dev.vercel.app/#project/termux-agent-alerts"><img src="showcase/termux-agent-alerts.webp" width="48%" alt="Termux Agent Alerts"></a>
  <a href="https://rohit-singh-dev.vercel.app/#project/stream-chat"><img src="showcase/stream-chat.webp" width="48%" alt="Stream Chat"></a>
</p>

## Try Murmur (Current Releases)

- **Windows Desktop — [Download v0.4.0 (unsigned Windows x64 installer)](https://github.com/rohitsinghcoder/murmur-desktop/releases/tag/v0.4.0)** · [Watch the 16.7-second interface tour](https://github.com/rohitsinghcoder/murmur-desktop/releases/download/v0.4.0/Murmur-Desktop-Tour.mp4) · [Report a bug or idea](https://github.com/rohitsinghcoder/murmur-desktop/issues/new/choose)
  - Unsigned Windows x64 installer (`MurmurSetup-0.4.0.exe`) with published `SHA256SUMS.txt` for Windows 10 (1809+) and Windows 11. No native ARM64 release binary is attached (source setup supports x64 and ARM64).
  - Runs offline English speech recognition on CPU with NVIDIA Parakeet TDT 0.6B v2 via `sherpa-onnx`, plus optional user-configured Gemini or Groq cloud modes (cloud modes send audio and vocabulary to the selected provider).
- **Android — [Download v3.0-beta.21 (signed arm64 beta APK)](https://github.com/rohitsinghcoder/Murmur/releases/tag/v3.0-beta.21)** · [Beta branch (`codex/android-beta`)](https://github.com/rohitsinghcoder/Murmur/tree/codex/android-beta) · [Report a bug or idea](https://github.com/rohitsinghcoder/Murmur/issues/new/choose)
  - Signed arm64 prerelease APK (`com.murmur.app.beta`, coexists with Murmur 2.1 on `main`) with published `SHA256SUMS.txt` for Android 10+. Physical-device testing is pending; arm64 device feedback is welcome.
  - Dictate via the `Murmur Voice` keyboard or the `Quick Dictate` Quick Settings tile without an Accessibility service. Includes CPU-only English offline recognition (downloadable in Settings) and optional Gemini or Groq keys.
  - The optional Snapdragon QNN runtime and Murmur Key companion (`com.murmur.snap`) are separate experimental developer builds excluded from the public beta APK.

[![Murmur Desktop showing the offline engine, Right Ctrl shortcut, and sample dictations](https://github.com/rohitsinghcoder/murmur-desktop/blob/v0.4.0/docs/murmur-home.png?raw=true)](https://github.com/rohitsinghcoder/murmur-desktop/blob/v0.4.0/docs/murmur-home.png)

*Murmur Desktop `v0.4.0` screenshot and [interface tour](https://github.com/rohitsinghcoder/murmur-desktop/releases/download/v0.4.0/Murmur-Desktop-Tour.mp4) use sample dictation history.*

## Open Source Projects

| Project | What it does | Stack |
| --- | --- | --- |
| [**Folio Voice**](https://github.com/rohitsinghcoder/folio-voice) | Interactive visual article reader turning AI research blogs & long-form posts into studio-grade Gemini TTS narration with millisecond word sync & live-synced charts ([Live App](https://folio-voice-six.vercel.app)) | Next.js 15 · React 19 · Gemini TTS · Neon Postgres · Cloudflare Browser Rendering · Clerk |
| [**Stream Chat**](https://github.com/rohitsinghcoder/stream-chat) | Private sub-50ms synchronized screening rooms with live chat & Discord-style WebRTC voice/video channels ([Live Demo](https://stream-chat.rohitsinghten.workers.dev)) | Cloudflare Workers · Durable Objects · D1 · React 19 · Hono · WebRTC |
| [**Murmur**](https://github.com/rohitsinghcoder/Murmur) | Offline CPU & optional cloud voice typing for Android — floating bubble on `main` (2.1), and voice keyboard, Quick Dictate & optional Live Alerts in the [signed arm64 `v3.0-beta.21` prerelease](https://github.com/rohitsinghcoder/Murmur/releases/tag/v3.0-beta.21) (CPU-only English offline; experimental QNN and Murmur Key companion are separate developer builds) | Kotlin · Android · sherpa-onnx · NVIDIA Nemotron · Gemini · Groq |
| [**Murmur Desktop**](https://github.com/rohitsinghcoder/murmur-desktop) | Offline CPU & optional cloud voice typing for Windows — hold Right Ctrl, speak, release, with dictionary, snippets & Voice-Edit ([unsigned x64 `v0.4.0` installer](https://github.com/rohitsinghcoder/murmur-desktop/releases/tag/v0.4.0), [tour](https://github.com/rohitsinghcoder/murmur-desktop/releases/download/v0.4.0/Murmur-Desktop-Tour.mp4); source setup for x64 & ARM64) | Python · Windows · sherpa-onnx · NVIDIA Parakeet & Nemotron · Gemini · Groq |
| [**Pinned**](https://github.com/rohitsinghcoder/Pinned) | Minimal 100% offline Android app that pins reminders in your notification shade until done — zero internet permission, zero third-party deps ([APK](https://github.com/rohitsinghcoder/Pinned/releases/latest)) | Kotlin · Jetpack Compose · Material 3 |
| [**OpsForge / Gem**](https://github.com/rohitsinghcoder/opsforge) | Interactive 3D studio portfolio with blueprint diagnostics, AI code playground, command palette & Convex analytics ([Live Demo](https://gem-one-iota.vercel.app)) | React 19 · React Three Fiber · Framer Motion · Convex · Clerk · Gemini |

## Focus Areas

- **Offline-capable & hybrid voice software** — On-device CPU speech recognition, optional user-configured cloud providers, and local-first Android utilities
- **AI-native audio & reading tools** — TTS narration, word-level alignment, synced visual extraction, mobile-first PWAs
- **Real-time edge systems** — Cloudflare Workers, SQLite Durable Objects, WebSockets, WebRTC
- **Mobile & desktop polish** — Kotlin/Jetpack Compose, Python desktop utilities, responsive web interfaces

---

All original projects above are MIT-licensed — issues, ideas, and pull requests are welcome.
