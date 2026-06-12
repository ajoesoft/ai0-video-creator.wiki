# 欢迎来到 ai0-video-creator GitHub Wiki (首页)

`ai0-video-creator`（AI 智能视频创作工作站）是一款面向专业音视频创作者、极客、教育开发者及自媒体从业者打造的多功能、全链路桌面端创作套件。本产品打通了从 **“AI 原生创意策划/文案脚本编写”** 到 **“多模态画面渲染、高清配音同步、甚至是高保真 LipSync 音唇同步翻译”** 的闭环管线。

---

## 🧭 Wiki 导航指南 (Navigation)

为了便于您快速了解技术栈与操作流程，本 Wiki 已经按功能划分为以下核心板块：

1. 🏠 **[[Home|首页 (Welcome Hub)]]**：系统全局概述、混合环境适配理念、主要技术栈构成。
2. 🎬 **[[Scenes-and-Workbenches|核心创作场景与可视化工作站]]**：五大创作模式设计细则、双模型封面生成（`z-image-turbo`/`qwen-image-2512`）、多媒体路由。
3. 🗄️ **[[Database-and-Migration|SQLite 数据库架构与 11 步自愈迁移]]**：高性能 SQLite 数据库物理 Schema、11 个 Migration 迁移步序列、LocalStorage 回退机制、锁库故障一键自愈。
4. 🤖 **[[AI-Integration-and-Services|AI 核心总线与云端/本地服务集成]]**：统一 `@google/genai` (Gemini SDK)、本地 Ollama 调用、ComfyUI 渲染接口与 LipSync/Wav2Lip 视频重构接口。
5. 🏗️ **[[Development-and-Build|环境初始化、系统设置与打包发布]]**：依赖环境准备、冷启动开发模式、CUDA 推理负载调优、多平台构建及日志排除。

---

## 🌌 系统设计哲学：模块化与对称架构

`ai0-video-creator` 设计了一套高度解耦且**环境感知的非对称（Asymmetric）双通道架构**：

```
                    ┌─────────────────────────┐
                    │  React 19 & Tailwind v4 │
                    │    Frontend SPA Engine  │
                    └────────────┬────────────┘
                                 │
                   环境感知自动探测 (isTauri)
                                 │
                ┌────────────────┴────────────────┐
                ▼                                 ▼
    ┌───────────────────────┐         ┌───────────────────────┐
    │  Tauri v2 Desktop App │         │ Web Preview Container │
    │ ─── ─── ─── ─── ─── ──│         │ ─── ─── ─── ─── ─── ──│
    │  • Rust Shell & APIs  │         │  • Mock Interfaces    │
    │  • Embedded SQLite   │         │  • LocalStorage &     │
    │  • OS Native FS & Dial│         │    IndexedDB          │
    │  • ComfyUI WebSocket  │         │  • Gemini Direct SDK  │
    └───────────────────────┘         └───────────────────────┘
```

本产品能够根据顶层 `window.__TAURI_INTERNALS__` 的存在状态，在桌面原生运行态与浏览器隔离沙箱（Web iframe）交互中自由横跳：
* **在桌面端环境（Tauri）**：它会解锁全部系统层 API。包括通过 `tauri-plugin-fs` 进行分帧媒体文件读写、调用外部 Python 解释执行器、以及通过 `tauri-plugin-sql` 让主进程在本地应用数据路径（Windows 下 `%APPDATA%`，macOS 下 `~/Library/Application Support/`）下创建并读取零琐碎、防损坏的高性能 SQLite 事务型主库。
* **在 Web 预览端环境（Web Frame）**：它会智能降级成静态无痕 SPA，将持久化状态保存、项目词典列表、全局配置信息，备份并存储至浏览器的 `LocalStorage` 或 `IndexedDB` 中，从而确保了极高的多段迁移能力和跨平台体验。

---

## 🛠️ 为什么选择这个组合？

* **极致的速度**: 前端放弃了老旧的 CSS 库，改为采用全新 **Tailwind CSS v4.0** 编译期分析模式。与 `@tailwindcss/vite` 深度融合，做到零无用类打包，页面瞬时响应。
* **物理丝滑**: **Motion v12** 动作编排框架（原 Framer Motion）负责全部页面的进出场动画与重排动效（Layout Animations），杜绝渲染过程中的画面抖动。
* **更安全的 AI 请求**: 配合官方 `@google/genai` TS 包，提供直截了当的类型定义，让大模型在短视频拆句、多国语言本地化译配、单词生成图片描述的过程中提供确定性的 JSON 结构输出。

---

> ℹ️ **下一步开发导游**：
>
> 想要了解如何快速启动并在本地编译此应用程序？请导航至 **[[Development-and-Build|环境初始化、系统设置与打包发布]]** 章节。
