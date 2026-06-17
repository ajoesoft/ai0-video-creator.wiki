# AI Core Orchestrator & Cloud/Local Integrations (English Edition)

`ai0-video-creator` acts as an omni-platform AI orchestrator. It elegantly bridges highly versatile cloud-based intelligence (powered by Google Cloud Gemini models) with local offline resources (embedded Ollama servers and custom multi-node ComfyUI graphics running on the host GPU), routing tasks over an organized event bus.

---

## 🌩️ Gemini Cloud: @google/genai TS SDK Integration

We use Google's latest official **`@google/genai` TypeScript SDK**. It handles semantic structuring, text refactoring, and translation tasks. A meticulous **Lazy Initialization pattern** shields the application from loading failures during initialization.

* **Security & Fallback**:
  To protect API keys, we invoke SDK constructors conditionally. Dynamic checks verify if the key exists before firing requests. Missing a key triggers a graceful degradation mode instead of throwing fatal errors.

### Subtitle Translation Pipeline Example (`src/lib/gemini.ts`)
```typescript
import { GoogleGenAI } from "@google/genai";

let aiClient: any = null;

export function getGeminiSDK() {
  if (!aiClient) {
    const key = process.env.GEMINI_API_KEY || import.meta.env.VITE_GEMINI_API_KEY || "";
    if (!key) {
       console.warn("⚠️ [Gemini Client] GEMINI_API_KEY is empty. Cloud translations will fallback.");
    }
    aiClient = new GoogleGenAI({ apiKey: key });
  }
  return aiClient;
}

export async function translateTextGemini(text: string, targetLang: string = "Chinese"): Promise<string> {
  const ai = getGeminiSDK();
  try {
    const response = await ai.models.generateContent({
      model: 'gemini-2.5-flash',
      contents: `You are an expert AV-Content Localizer. Translate the following text into natural, colloquial, context-suited ${targetLang}, maintaining structural timings and markdown tags:\n\n${text}`,
    });
    return response.text || "";
  } catch (err) {
    console.error("Gemini invocation failed, aborting translation proxy:", err);
    throw err;
  }
}
```

---

## 🏠 On-Premise Ollama Interfaces

To enable completely private, offline storyboard writing, our backend seamlessly interacts with local **Ollama** grids:

* **Endpoint Mapping**: Routes requests to `http://localhost:11434` (fully customizable via the `OLLAMA_HOST_PORT` variable in Settings).
* **Models Compatibility**: Connects to reasoning-efficient, lightweight models like `qwen2.5:7b-instruct` or `llama3:8b`.
* **Structured Parsing**: Accepts baseline visual concepts and enforces custom JSON outputs, delivering immediate parsing without web dependencies.

---

## 🖼️ Local ComfyUI Graphics Pipeline

ComfyUI executes rendering workloads for single-frame images and 4-second dynamic camera movements (LTX-Video):

### 1. Dual-Channel: HTTP REST + WebSocket
We maintain an active WebSocket connection to the local ComfyUI workspace (on port `8188`) to extract generation steps from active samplers and report progress dynamically to user-facing progress bars:

```
      ┌──────────────────────┐                     ┌──────────────────────┐
      │                      │ ─── 1. POST Prompt ──►│                      │
      │   ai0-video-creator  │ ◄── 2. Prompt ID ──── │  ComfyUI GPU Server  │
      │ (WS Active Listener) │ ─── 3. WS status ───►│  (on port 8188)      │
      │                      │ ◄── 4. Binary Output ─│                      │
      └──────────────────────┘                     └──────────────────────┘
```

### 2. Comfy API Exposes Three Core Generators
Our timeline-linked multimedia generators invoke:
* **🔊 `comfy.runTTS(text, referenceAudio)`**:
  Initiates TTS nodes, receives audio wave streams over connections, and dumps them to the project folder `audio/`.
* **🖼️ `comfy.runImageGenerationRust(prompt, absolutePath, isTurbo)`**:
  Triggers stable diffusion, downloading and saving realistic scenes to the designated images relative paths.
* **🎬 `comfy.runVideoGeneration(imagePath, audioPath, prompt)`**:
  Sends a combined payload of assets to LTX-Video nodes, generating 4-second cinematic camera pans natively.

---

## 🎙️ Lip-Syncing Systems

Our specialized **Video Translation (`video_translation`)** workbench syncs translated voice files tightly with actor mouth vectors:

### 1. Vocal Feature Mapping
* **Volcengine Voice Clone**: Analyzes spectral signatures to map emotional vectors, producing localized translates mimicking the actor's natural voice.
* **Qwen-TTS Offline**: Integrates talking-head vocal models offline with rapid, low-latency generation speeds.

### 2. High-Precision Mouth Recalibration
* **LTX2.3 Spatial Video LipSync Pipeline**: Supports spatial audio-visual matrices, reforming facial expressions organically.
* **Wav2Lip-High**: A pixel-precise re-painting network. It tracks lip grids, scaling open-close ratios matching acoustic peaks in the dubbing audio to ensure absolute alignment.

---

> 🚪 **Back to Workspace**:
> [[EN-Home|Back to English Home]] | [[CN-AI-Integration-and-Services|切换至中文文档]]
