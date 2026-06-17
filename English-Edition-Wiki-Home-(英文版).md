# Welcome to the ai0-video-creator Wiki (English Edition)

`ai0-video-creator` is a feature-rich, full-pipeline desktop creative suite designed for professional audio/video creators, developers, educational architects, and independent video bloggers. This tool bridges the entire production lifecycle—ranging from **AI-native creative brainstorming, screenplay sequencing, and copywriting** to **multimodal frame diffusions, high-definition voiceover syncs, high-fidelity LipSync translations, and newly introduced native FFmpeg-powered timeline video rendering**.

---

## 🧭 English Wiki Navigation Guide

To help you gain full technical and architectural familiarity with this kit, our documentation structure is divided into the following main functional chapters:

1. 🏠 **[[EN-Home|Welcome Hub (Home Page)]]**: High-level system overview, cross-environment adaptive runtime rules, and central design goals.
2. 🎬 **[[EN-Scenes-and-Workbenches|Workbenches & Creation Scenes]]**: Detailed guide on our five major workbenches, dual-model cover designs (`z-image-turbo`/`qwen-image-2512`), the visual timeline editor, automated inline media generators (TTS, SD image, LTX Video), and localized FFmpeg stitching pipelines.
3. 🗄️ **[[EN-Database-and-Migration|Database Schema & Auto-Healing Migrations]]**: High-performance embedded SQLite database physical layout, the 11-step migration lifecycle, the robust LocalStorage backup/disaster-recovery fallback, and automatic lock/mismatch recovery triggers.
4. 🤖 **[[EN-AI-Integration-and-Services|AI Integrations & Core Services Bus]]**: Production patterns for `@google/genai` (Google's latest Gemini SDK), local Ollama offline endpoints, ComfyUI backend server APIs with dynamic WebSocket feedback tracking, and LipSync/Wav2Lip model orchestrators.
5. 🏗️ **[[EN-Development-and-Build|Bootstrapping, Global Settings & Packaging]]**: Configuring host requirements (CUDA runtime, local Ollama, Python, and the **FFmpeg executable binaries**), environment path bindings with real-time status diagnostics, cold-start commands, cross-platform builds, and diagnostic troubleshooting.

---

## 🌌 System Architecture: Environment-Aware Asymmetric Pipeline

`ai0-video-creator` is architected around a highly decoupled, **environment-aware asymmetric dual-pipeline**:

```
                    ┌─────────────────────────┐
                    │  React 19 & Tailwind v4 │
                    │    Frontend SPA Engine  │
                    └────────────┬────────────┘
                                 │
                   环境感知自动探测 / Environment Detection (isTauri)
                                 │
                ┌────────────────┴────────────────┐
                ▼                                 ▼
    ┌───────────────────────┐         ┌───────────────────────┐
    │  Tauri v2 Desktop App │         │ Web Preview Container │
    │ ─── ─── ─── ─── ─── ──│         │ ─── ─── ─── ─── ─── ──│
    │  • Rust Command Shell │         │  • Mock Interfaces    │
    │  • Embedded SQLite    │         │  • LocalStorage &     │
    │  • OS Native FS APIs  │         │    IndexedDB fallback │
    │  • ComfyUI WebSocket  │         │  • Gemini Direct SDK  │
    │  • Native FFmpeg Pipe │         │  • Mock WebAssembly   │
    └───────────────────────┘         └───────────────────────┘
```

The system continuously scans for Tauri runtime flags to execute smooth, localized behavior:

* **In Desktop Mode (Tauri)**: Unlocks full native operating-system capabilities. This incorporates robust disk operations via `tauri-plugin-fs`, running local Python processes, and using `tauri-plugin-sql` to maintain a transaction-safe SQLite database isolated in user state directories. With the newly integrated `run_ffmpeg_cmd` command, once the FFmpeg executable is bound in Settings, users can invoke command-line transcoding parameters natively to render composite MP4 videos; the timeline editor also provides buttons to generate vocal voiceovers, SD background art, and Sora-like LTX-Video camera frames via ComfyUI WebSocket queues, updating track lengths immediately.
* **In Web Simulation Mode**: Gracefully degrades to a sandboxed, static SPA, saving setting variables and project lists securely in `LocalStorage` or `IndexedDB`, and utilizing mock adapters to simulate video concatenation, voiceover overlays, and timeline events.

---

## 🛠️ Platform Core Strengths

* **Lightning-fast Paints**: Built on the new compiler-optimized **Tailwind CSS v4.0** coupled with `@tailwindcss/vite` to drastically reduce final file footprints and enable native-feeling 60FPS UI paint rates.
* **Flawless Transitions**: Backed by **Motion v12** (Framer Motion) to drive responsive card reorder animations, fluid routing transitions, and snappy drawer openings with no lag.
* **Robust Type Safety**: Leverages Google's latest official `@google/genai` SDK, offering highly-predictable structured JSON outputs for screenwriting, dictionary breakdowns, and language localization tasks.
* **Timeline Integration**: Built-in actions to generate high-fidelity TTS voiceovers, SD backdrops, and LTX motion segments directly within timeline items.

---

> 🇨🇳 **中文文档传送门**:
> 寻找中文版本的 Wiki 页面？请前往 **[[CN-Home|中文版 Wiki 主页]]**。
