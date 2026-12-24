# Edge AI Video Engine

Autonomous **Node.js + FFmpeg** cloud microservice that renders vertical **9:16** short-form videos (Reels / Shorts / TikTok style) with neural voiceover, kinetic subtitles, multi-scene visual motion, and automated **WhatsApp** media delivery via Evolution API.

---

## Key Features

- **Multi-Scene Visual Pipeline:** Flux 9:16 AI imagery and curated vertical HD photography with Ken Burns motion (`zoom-in`, `pan-down`, `zoom-out`, `pan-right`).
- **Neural Voice Synthesis & Auto-Subtitles:** Uses `edge-tts` for free neural voiceovers with word-level VTT timestamps converted into animated ASS dynamic subtitles (Hormozi / Reels kinetic typography).
- **Strict Memory Governance:** Single-lane `p-queue` worker (`concurrency: 1`) tuned to stay under `300 MB RSS` inside lightweight containers (Docker `node:20-alpine`).
- **Automated WhatsApp Dispatch:** Sends rendered MP4 videos directly to WhatsApp recipients via Evolution API.
- **Schema Validation & Auto-Cleanup:** Request payloads validated with `zod`; temporary MP4 outputs served via `/videos` are automatically pruned after 1 hour.

---

## Stack

- **Runtime & API:** Node.js 20, Express 4, Zod, `p-queue`
- **Media & Graphics:** FFmpeg, `@napi-rs/canvas`, `edge-tts` (Python CLI), Montserrat Black/Bold typography
- **Messaging:** Evolution API (WhatsApp)
- **Container:** Docker (`node:20-alpine`)

---

## Project Structure

```text
edge-ai-video-engine/
├── Dockerfile              # Alpine image with Node 20, FFmpeg, fonts, and edge-tts
├── package.json            # Scripts: start, dev, test
├── src/
│   ├── server.js           # Express API, PQueue worker, cleanup & WhatsApp dispatch
│   ├── backgroundProvider.js # Multi-scene pipeline & font resolution
│   ├── sceneVisuals.js     # Visual asset provisioning
│   ├── subtitleGenerator.js # VTT → animated ASS kinetic subtitle converter
│   └── composer.js         # Video composition helpers
└── test/
    ├── composer.test.js
    └── pipeline.test.js
```

---

## Local Setup & Tests

```bash
npm install
npm test
npm start
```

Or run with Docker:

```bash
docker build -t edge-ai-video-engine .
docker run -p 3000:3000 edge-ai-video-engine
```

---

## Author

**Alejandro Chataing Avila** — [Portfolio](https://alejandro-chataing.pages.dev) · [GitHub](https://github.com/achatainga) · [NPM](https://www.npmjs.com/~achatainga)
