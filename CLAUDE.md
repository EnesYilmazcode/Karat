# Karat — AI-Powered Jewelry Design App

## Project Overview

Voice-first mobile app where users describe jewelry and an AI agent generates design specs and visualizations. Named "Karat" — the unit of gold purity, fitting for a jewelry design tool.

## Core Flow

```
User speaks → Smallest AI Pulse STT → text prompt
     → LLM agent (Claude) interprets jewelry intent → structured design spec
     → Image generation (DALL-E 3) → jewelry visualization
     → Display result + allow voice refinement
```

## Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Mobile framework | React Native + Expo | Windows-compatible, no Xcode needed |
| Testing | Expo Go (Android) / Android Emulator | No Mac required |
| Voice-to-text | Smallest AI Pulse STT | <70ms latency, streaming WebSocket |
| AI agent / design logic | Claude API (claude-haiku-4-5) | Fast, cheap, structured output |
| Image generation | OpenAI DALL-E 3 | Best jewelry photorealism |
| TTS (optional) | Smallest AI Waves Lightning | Reads back design descriptions |
| Backend | Node.js + Express (or Expo API routes) | Keeps API keys off the client |
| State management | Zustand | Lightweight, no boilerplate |
| Styling | NativeWind (Tailwind for RN) | Rapid mobile UI development |

## Smallest AI Integration

**Products being used:**
- **Pulse STT** — real-time speech-to-text via WebSocket, ~64ms TTBT
- **Electron SLM** — optional for on-device intent parsing (45ms TTFT)
- **Waves Lightning** — TTS for reading design results back to user (optional)

**SDK:** `npm install smallestai` (official Node/TS SDK)

**Auth:** Bearer token — `Authorization: Bearer <SMALLEST_API_KEY>`

**Key API flows:**
```
// STT: WebSocket stream
wss://api.smallest.ai/pulse/stream

// TTS: HTTP or WebSocket
POST https://waves.smallest.ai/waves/v2/lightning
```

> **SECURITY**: The API key in `smallestkey.md` must be moved to `.env` and never committed.
> Add `smallestkey.md` and `.env` to `.gitignore` immediately.

## Architecture

```
/Karat
  /app                  (Expo Router file-based routing)
    index.tsx           (home / voice input screen)
    design.tsx          (design result screen)
    history.tsx         (past designs)
  /components
    VoiceButton.tsx     (hold-to-record UI)
    DesignCard.tsx      (rendered jewelry visualization)
    TranscriptBubble.tsx (live STT transcript display)
  /services
    stt.ts              (Smallest AI Pulse STT WebSocket client)
    tts.ts              (Smallest AI Waves TTS)
    designAgent.ts      (Claude API call — interprets voice → jewelry spec)
    imageGen.ts         (DALL-E 3 call — spec → image)
  /store
    useDesignStore.ts   (Zustand store for session state)
  /api                  (backend or Expo API routes)
    /stt-token.ts       (issues ephemeral tokens, keeps key off client)
    /design.ts          (server-side Claude + DALL-E orchestration)
  /constants
    prompts.ts          (system prompts for jewelry design agent)
  .env                  (API keys — never commit)
  .gitignore
```

## Design Agent Prompt Strategy

The Claude agent receives the STT transcript and returns structured JSON:

```typescript
interface JewelryDesign {
  type: string;           // ring, necklace, bracelet, earrings, etc.
  metal: string;          // gold (karat), silver, platinum, rose gold
  stones: Stone[];        // gemstones, diamonds, etc.
  style: string;          // modern, vintage, minimalist, art deco, etc.
  details: string[];      // engravings, settings, textures
  imagePrompt: string;    // optimized DALL-E prompt for photorealistic render
  description: string;    // human-readable design summary (read back via TTS)
}
```

System prompt will enforce: jewelry domain only, consistent JSON schema, photorealistic DALL-E prompt crafting.

## User Experience Flow

1. **Home screen** — large voice button ("Hold to describe your jewelry")
2. **Recording** — live transcript shown as user speaks, waveform animation
3. **Processing** — skeleton loader while agent + image gen runs (~3-5 sec)
4. **Result screen** — full-bleed jewelry render + design specs card
5. **Refine** — "Hold to refine" button lets user iterate verbally
6. **Save / Share** — save to history, export image

## Windows Dev Setup

```bash
# Prerequisites (no Mac/Xcode needed)
# 1. Install Node.js LTS
# 2. Install Android Studio + Android SDK
# 3. Set ANDROID_HOME env variable

npm install -g expo-cli
npx create-expo-app karat --template blank-typescript
cd karat

# Key packages
npm install smallestai
npm install expo-av              # audio recording
npm install expo-permissions
npm install zustand
npm install nativewind
npm install @anthropic-ai/sdk    # Claude
npm install openai               # DALL-E 3
```

**Running on Android (no Xcode):**
```bash
npx expo start --android        # Android emulator or physical device via USB
```

## Key Technical Challenges

1. **Audio capture on mobile** — use `expo-av` to record audio, stream chunks via WebSocket to Pulse STT
2. **API key security** — all LLM/image gen calls go through a backend; never expose keys in the RN bundle
3. **Streaming STT display** — show live partial transcripts while user is still speaking
4. **Image gen latency** — DALL-E 3 takes 10-20s; show progressive loading with design spec text first
5. **Android-only dev** — test on Android emulator; iOS support can be added later from a Mac

## Milestones

- [ ] **M1** — Expo project scaffold + Android emulator running
- [ ] **M2** — Smallest AI Pulse STT connected, voice → text working on device
- [ ] **M3** — Claude design agent: text → structured jewelry spec JSON
- [ ] **M4** — DALL-E 3 image generation from spec → displayed in app
- [ ] **M5** — Full UX polish: voice button, transcript, results, history
- [ ] **M6** — Optional: Waves TTS reads design back, voice refinement loop
- [ ] **M7** — Backend/API route layer to secure all API keys

## Environment Variables

```
SMALLEST_API_KEY=sk_...         # Smallest AI (STT + TTS)
ANTHROPIC_API_KEY=sk-ant-...    # Claude (design agent)
OPENAI_API_KEY=sk-...           # DALL-E 3 (image generation)
```

## Notes

- The Atoms agent system in `smallestkey.md` is designed for phone call agents — not needed here. Use Pulse STT directly for in-app voice capture.
- Electron SLM could replace Claude for a lighter/cheaper on-device intent parsing step, but Claude gives better structured JSON reliability for now.
- "Karat" branding ties directly to jewelry (gold purity unit) — lean into this in UI.
