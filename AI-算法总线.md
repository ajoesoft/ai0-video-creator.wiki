# AI 核心总线与云端/本地服务集成指南 (中文版)

`ai0-video-creator` 是一个多端 AI 大模型协调套件。系统巧妙地将高度弹性的云端通用模型（Google Cloud Gemini 引擎）与本地算力（Ollama 本地推理与 ComfyUI 图形/视频渲染流水线）融合，并通过统一的后端事件管道进行调度。

---

## 🌩️ Gemini 云端模型：@google/genai TS SDK 集成

项目中引入了 Google 最新发布的 **`@google/genai` TypeScript SDK**。此包用于处理文本逻辑、翻译等高复杂度任务，并采用 **惰性初始化（Lazy Initialization）** 模式提升冷启动性能。

* **客户端初始化与安全保护**：
  为防范 API Key 泄漏，项目使用服务端机制隔离或惰性载入请求。我们在调起前会对 Key 的存在性做出细致监测。若处于空密钥环境，则前端会默默降级，防止应用因为未配置密钥而在加载阶段报出 Fatal 崩溃。

### 统一调用网关设计示例 (`src/lib/gemini.ts`)
```typescript
import { GoogleGenAI } from "@google/genai";

let aiClient: any = null;

export function getGeminiSDK() {
  if (!aiClient) {
    const key = process.env.GEMINI_API_KEY || import.meta.env.VITE_GEMINI_API_KEY || "";
    if (!key) {
       console.warn("⚠️ [Gemini Client] GEMINI_API_KEY 暂时为空，应用功能可能会受限。");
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
    console.error("Gemini 调用失败，已熔断:", err);
    throw err;
  }
}
```

---

## 🏠 Ollama 本地化大语言模型接口

为了全面拥抱私有化离线创作，系统内置了对本地 **Ollama** 服务集群的请求适配。

* **网关与端口指定**：本地客户端默认指向 `http://localhost:11434` （端口可通过软件系统设置页 `OLLAMA_HOST_PORT` 动态更改）。
* **内置调用模型**：系统首选轻量、逻辑密度极高的 `qwen2.5:7b-instruct` 或 `llama3:8b` 等模型。
* **分镜自动解构算法**：当用户输入一段基础的视觉想法，前端脚本配合 Ollama 会为其配比 SYSTEM Json 描述模板，使其在零网络延迟下瞬间回传结构化且类型安全的分镜 JSON 对象。

---

## 🖼️ ComfyUI 高清图像/视频生成桥梁与实时状态监听

ComfyUI 承担了 `ai0-video-creator` 中大多数短视频一帧生图及 4 秒动态连贯分镜（LXT2.3 / CogVideo）的渲染计算。

### 1. 双向通信：HTTP REST + WebSocket
软件通过高频 WebSocket 管道维持与 ComfyUI（默认端口 `8188`）的主动链接，以追踪每一帧在各节点（K-Sampler, VAE Encode）的完成百分比：

```
      ┌──────────────────────┐                     ┌──────────────────────┐
      │                      │ ─── 1. POST Prompt ──►│                      │
      │   ai0-video-creator  │ ◄── 2. Prompt ID ──── │  ComfyUI GPU Server  │
      │ (WS Active Listener) │ ─── 3. WS status ───►│  (on port 8188)      │
      │                      │ ◄── 4. Binary Output ─│                      │
      └──────────────────────┘                     └──────────────────────┘
```

### 2. 核心 ComfyUI 类暴露的多模态管道驱动
时间轴上的 “生成配音”、“生成图片”、“生成视频” 按钮对应的底层接口：
* **🔊 `comfy.runTTS(text, referenceAudio)`**：
  提交 TTS 配音节点，从 ComfyUI 端接收 MP3 声学字节流并写入本地项目 `audio/` 目录中。
* **🖼️ `comfy.runImageGenerationRust(prompt, absolutePath, isTurbo)`**：
  根据视觉构图词启动绘图节点，将摄影级大图下载写盘。
* **🎬 `comfy.runVideoGeneration(imagePath, audioPath, prompt)`**：
  结合上一步生成的底画图像与配音，向 LTX-Video 节点提交动作向量，生成 4s 的 MP4 动态短分镜。

---

## 🎙️ 口音克隆与音唇对齐外部管线

在 **视频翻译与音唇同步（`video_translation`）** 特化工作站中，其核心难点在于翻译后的音频如何能够不失真地适配至原视频人物口型。

### 1. 声音特征提取与情感合成
* **火山引擎声音克隆**：提取原始演员的音频声谱并注册情感模型，高清晰度还原原声音色与多语种情感演播。
* **Qwen-TTS 驱动**：支持无延迟、多角色对白的离线拟真合成。

### 2. 高精密音唇形变复刻
* **LTX2.3 Spatial Video LipSync Pipeline**：支持空间视频格式与三维仿射口型形变重绘，能够完美契合面部微表情起伏。
* **Wav2Lip-High**：逐帧对说话五官进行区域重绘，通过分析生成配音的分贝声学峰值，完美对齐角色面部口型。

---

> 🚪 **返回主页 (Back to Home)**:
> [[CN-Home|返回中文主页]] | [[EN-AI-Integration-and-Services|View English Edition]]
