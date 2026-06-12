# AI 核心总线与云端/本地服务集成

`ai0-video-creator` 是一个多端 AI 大模型协调套件。系统巧妙地将高度弹性的云端通用模型（由谷歌云 Gemini 引擎提供）与本地算力（Ollama 本地推理与 ComfyUI 图型/视频渲染流水线）融合，并通过统一的事件管道进行调度。

---

## 🌩️ Gemini 云端模型：@google/genai TS SDK 集成

项目中采用的是 Google 最新发布的 **`@google/genai` TypeScript SDK**。此包原生支持高性能文本逻辑计算、多语言精确翻译，并采用**惰性初始化模式（Lazy Initialization）**进行性能调优。

### 1. 客户端初始化与保护
为防范 API Key 泄露，SDK 被封锁在特定的中介处理层中。系统会首先尝试在执行请求时动态拉取 `.env` 及内置的环境变量。在使用前进行非空检测，从而使项目在未配置密钥时能够静默回退，不阻碍主界面生命周期的启动。

### 2. 核心文本翻译代理 (`src/lib/gemini.ts`)
下面是用于对 SRT / SRG 字幕时间轨进行对等段落句式翻译的 Gemini 核心框架代码段：
```typescript
import { GoogleGenAI } from "@google/genai";

let aiClient: any = null;

export function getGeminiSDK() {
  if (!aiClient) {
    const key = process.env.GEMINI_API_KEY || import.meta.env.VITE_GEMINI_API_KEY || "";
    if (!key) {
       console.warn("⚠️ [Gemini Client] GEMINI_API_KEY is currently empty. Please configure in settings.");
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
      contents: `You are an expert AV-Content Localizer. Translate the following text into natural, colloquial, context-suited<sup>1</sup> ${targetLang}, maintaining structural timings and markdown tags:\n\n${text}`,
    });
    return response.text || "";
  } catch (err) {
    console.error("Gemini invocation failed, aborting translation proxy:", err);
    throw err;
  }
}
```

---

## 🏠 Ollama 本地化大语言模型接口

为了全面拥抱私有化本地离线脚本编写，系统内置了对 **Ollama** 服务集群的请求适配。

* **网关配置**：本地客户端默认指向 `http://localhost:11434` （端口可通过软件系统设置页 `OLLAMA_HOST_PORT` 更改）。
* **内置调用模型**：系统首选轻量、逻辑密度极高的 `qwen2.5:7b-instruct` 或 `llama3:8b`。
* **业务模式**：用户输入基础影片大纲，前端封装 SYSTEM Prompt 请求 Ollama。返回的分镜头（Scene Split）会在控制台解析为标准项目文件。

---

## 🖼️ ComfyUI 高清图像/视频生成桥梁

ComfyUI 承担了 `ai0-video-creator` 中大多数短视频一帧生图及 4 秒动态连贯分镜（LXT2.3 / CogVideo）的渲染运算职责。

### 1. 通信机制：HTTP REST + WebSocket
软件通过高频 WebSocket 管道维持与 ComfyUI（默认端口 `8188`）的主动链接，以追踪每一帧在各节点（K-Sampler, VAE Encode）的完成百分比：

```
     ┌──────────────────────┐                     ┌──────────────────────┐
     │                      │ ─── 1. POST Prompt ──►│                      │
     │                      │ ◄── 2. Prompt ID ──── │                      │
     │ ai0-video-creator    │                       │ ComfyUI GPU Server   │
     │ (前台 WebSocket 监听) │ ─── 3. WS status ───►│ (port 8188)          │
     │                      │ ◄── 4. Binary Output ─│                      │
     └──────────────────────┘                     └──────────────────────┘
```

### 2. 精选多模态节点方案
* **`z-image-turbo`**：基于 Lightning 蒸馏或 SDXL-Turbo 的极速单步出图节点流。极高效率，耗时极短，专为封面秒出图、大面积草稿演示设立。
* **`qwen-image-2512`**：集成了 Qwen2.5-VL 多模态图像解译的多节点，能够识别和生产中英混排、具有写实光影和质感的大幅宣传画或学习卡片示意图。

---

## 🎙️ 口音克隆与音唇对齐外部管线 (Audio-Visual LipSync)

在 **视频翻译与音唇同步（`video_translation`）** 特化工作站中，其核心难点在于翻译后的音频如何能够不失真得适配至原视频人物口型。

### 1. 声音克隆与合成（TTS Pipeline）
* **火山引擎配音（Volcengine Voice Clone App）**：支持注册用户声音特征序列文件，利用其火山引擎企业级接口瞬间生成带有发音情绪的拟真克隆音频轨。
* **Qwen3-TTS 驱动**：适用于快速多角色对话台词离线配音合成。

### 2. 音唇同步对准技术（LipSync Core）
* **LTX2.3 Spatial Video LipSync Pipeline**：支持空间视频格式与三维仿射口型形变重绘，能够完美契合面部微表情起伏。
* **Wav2Lip-High**：一种经典的逐帧嘴形贴片比对神经网络。在检测到视频中存在五官边界时，其内部会采用三联体模型评估音频的分贝和声学特征，从而重绘视频人物口型，使口形与语音达成 100% 对齐。
