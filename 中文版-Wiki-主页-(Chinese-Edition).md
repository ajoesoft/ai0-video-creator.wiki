# 欢迎来到 ai0-video-creator 智能创作套件 Wiki (中文版)

`ai0-video-creator`（AI 智能视频创作工作站）是一款面向专业音视频创作者、极客、教育开发者及自媒体从业者打造的多功能、全链路桌面端创作套件。本产品打通了从 **“AI 原生创意策划/文案脚本编写”** 到 **“多模态画面渲染、高清配音同步、高保真 LipSync 音唇同步翻译以及全新加入的 FFmpeg 本地时间轴视频渲染”** 的全生命周期闭环管线。

---

## 🧭 中文 Wiki 导航指南

为了便于您快速了解技术栈与操作流程，本 Wiki 已划分为以下核心板块：

1. 🏠 **[[CN-Home|首页 (Welcome Hub)]]**：系统全局概述、混合环境适配、最新集成架构。
2. 🎬 **[[CN-Scenes-and-Workbenches|核心创作场景与可视化工作站]]**：五大智能场景面板、双模型卡片分镜生成、多媒体轨道编辑器、内置生成工作流（TTS、SD 绘图、LTX 视频生分镜）及本地 FFmpeg 物理合流渲染。
3. 🗄️ **[[CN-Database-and-Migration|SQLite 数据库架构与自愈迁移]]**：高性能 SQLite 数据库物理 Schema、11 步 Migration 迁移序列、LocalStorage 备份容灾机制、锁库故障一键重置。
4. 🤖 **[[CN-AI-Integration-and-Services|AI 核心总线与云端/本地服务集成]]**：统一 `@google/genai` (Gemini SDK) 调度、本地 Ollama 框架连接、ComfyUI 渲染接口层与 LipSync/Wav2Lip 视频重构接口。
5. 🏗️ **[[CN-Development-and-Build|环境初始化、系统设置与打包发布]]**：系统级依赖（CUDA、Ollama、Python、**FFmpeg 视频核心**）路径指定与热切换、冷启动开发模式、多平台编译与调试排错。

---

## 🌌 系统设计哲学：环境感知的对称/非对称架构

`ai0-video-creator` 设计了一套高度解耦且**环境感知的非对称（Asymmetric）双通道架构**：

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

本产品能够根据顶层 `window.__TAURI_INTERNALS__` 的存在状态，在桌面原生运行态与浏览器隔离沙箱（Web iframe）之间无缝切换：

* **在桌面端环境 (Tauri / Desktop Mode)**：解锁全部系统层及操作系统 API。包括通过 `tauri-plugin-fs` 进行分帧媒体文件读写、调用外部 Python 解释执行器、以及通过 `tauri-plugin-sql` 让主进程在本地应用数据路径下创建安全隔离数据库。同时，通过全新加入的 `run_ffmpeg_cmd` 命令，用户配置好 FFmpeg 路径后，可直接在本地调用 FFmpeg 命令行，合并拼接所有的画面轨道、音频音轨及加载字幕，导出真正的 MP4 影片；时间轴编辑器支持一键通过 ComfyUI 实时生成配音音频、SD 场景大片底图、以及 Sora 级 LTX-Video 镜头片段，并在生成后立即拼回轨道。
* **在 Web 预览端环境 (Web Simulation Mode)**：自动降级为轻量级的静态无痕 SPA，将持久化状态保存、项目词典列表、全局配置信息存储至浏览器的 `LocalStorage` 或 `IndexedDB` 中，并通过 Web Mock 技术模拟音频合流、视频序列及时间轴事件。

---

## 🛠️ 核心开发底座特点

* **极致的速度 (Lightning-fast)**: 前端全面引入 **Tailwind CSS v4.0** 编译期分析器，与 `@tailwindcss/vite` 开展深度底层融合，生成极简化 CSS 样式表，确保在桌面容器中提供 60FPS 极速渲染。
* **物理级丝滑 (Flawless Transitions)**: 由 **Motion v12** (Framer Motion) 驱动的转场与列表展开状态排版弹性动效，带给音视频制作者无任何卡顿的尊享创作质感。
* **强健的 AI 类型约束**: 搭载 Google 官方最新 `@google/genai` TypeScript 驱动库，使用统一的 API 特征，赋能短视频分句剧本设计、多语言脚本润色和分镜大纲构想。
* **全生命周期生成面板 (Integrated Generation)**: 时间轴卡片新增生成音频、生成图片、生成分镜按钮，在编辑器中一站式完成所有媒体切片。

---

> 🇬🇧 **English documentation portal**:
> Looking for the English edition? Please proceed to **[[EN-Home|English Wiki Home]]**.
