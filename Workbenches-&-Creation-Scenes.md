# Workbenches & Specialized Creative Scenes Manual (English Edition)

`ai0-video-creator` comes bundled with **five specialized creative workflows** and respective visualization workspaces (Workbenches). Each scene has been crafted from scratch for dedicated logical outputs, dynamically routing UI elements and active data streams based on the project's `scene_type`.

---

## 🧭 Main Routing & Dynamic View Dispatching

The React frontend handles project bootstrap securely via the central `/src/pages/ProjectDetail.tsx` workspace gateway. After SQLite / Browser fallback checks load the active project record, the UI directs you to your specific layout:

* `short_video`, `story`, and `dialogue` scenes spin up our step-by-step assistant framework: **AI script copywriting**, **Visual framing design**, **Audio voice-over config**, and **Multi-track timeline coordination with custom native FFmpeg rendering**.
* `word` scenes load our comprehensive lexicon editor: **[[EN-Scenes-and-Workbenches#4-单词与学习卡片工坊-word|4. Vocabulary & Lexicon Workbench (word)]]**.
* `video_translation` scenes activate our frame-accurate video-translation terminal: **[[EN-Scenes-and-Workbenches#5-视频翻译与口型对齐工作站-video_translation|5. Video Translation Hub (video_translation)]]**.

---

## 🚀 Five Core Scenes Demystified

### 1. Vertical Short Videos (`short_video` / 9:16 Portrait Canvas)
* **Best For**: Micro-captures designed for TikTok, Instagram Reels, and YouTube Shorts. Covers fast-paced 15-60s dynamic vertical snippets.
* **Architecture**:
  1. Input a baseline creative description or outline, then let Gemini/Ollama segment ideas into line-by-line dialogues.
  2. Each line triggers an SD prompt to render background frame nodes on local ComfyUI GPU engines, scaling to matching audio track lengths.
  3. Direct access to visual presets adjustments to generate high-speed rendering outputs.

### 2. Horizontal Storybook Compositions (`story` / 16:9 Landscape Frame)
* **Best For**: Cinematic horizontal screenplays, historical audiobook visuals, and side-scroll movie compositions.
* **Architecture**:
  1. Heavily structures **Storyboard continuity** by appending style descriptors, protecting key characteristics across frames.
  2. Drag-and-drop structural timeline nodes with direct, real-time previewing actions.
  3. Supports elegant frame transition effects like Cross-fade overlays.

### 3. Multi-Actor Dialogue Synthesizers (`dialogue` / Voice Casting Lab)
* **Best For**: Screenplays with multiple characters, deep custom voice clones alignments, and multi-speaker talking scenes.
* **Architecture**:
  1. **Cast list registry**: Manage custom characters, giving each speaker their own headshot avatar and distinct vocal profile.
  2. **Script voice mapping**: Every sentence belongs to a specific cast member, routing generations automatically to specified voice synthesis blocks.
  3. **Wav alignment**: Automatically measures generated WAV durations to scale idle and active mouth timelines dynamically.

### 4. Vocabulary & Lexicon Workbench (`word` / Visual Flashcards)
* **Best For**: Language-learning courses requiring 1:1 or 9:16 flashcards embedded with contextual graphic backdrops.
* **Specialized Features**:
  * **Alphanumeric Index (A-Z)**: Floating quick-index slider on left screens provides fast, reactive filtering across extensive dictionaries.
  * **Properties editor**: Dedicated input boxes for IPA (International Phonetic Alphabet) and automatic translations syncing.
  * **Auto prompt creator**: Employs Qwen to structure professional prompts for graphic textures and multi-second LTX dynamic camera directions out of single words.
  * **Direct Timeline Generators**: In the timeline panel, click the voiceover (TTS), background (SD), or camera clip (LTX) buttons to generate and merge assets directly into your work tracks with intuitive loading progress widgets.

### 5. Video Translation Hub (`video_translation` / Lip-Sync Alignment Station)
* **Best For**: Translating vocal screenplays, cloning speakers' custom acoustics, and syncing lip movements perfectly.
* **Specialized Features**:
  * **Frame-Accurate Subtitle Timeline**: Precise drag-and-drop operations on HTML5 canvas blocks.
  * **Auto Translation Pipeline**: Sends lines to Gemini or Ollama models for natural, conversational translation workflows.
  * **Voice Clones Match Engine**: Pairs outputs with Qwen-TTS to clone actor voices while preserving emotional dynamics.
  * **Neural Lip-Syncing Renderers**: Integrates LTX keypoints and Wav2Lip models to paint mouth frames dynamically matching newly synthesized spoken files.

---

## 🎨 Creative Timeline & Native FFmpeg Renderer

We have deeply integrated a **local native-level media rendering core** directly within our Timeline Workbench!

```
                   用户点击渲染 🎬 Run Video Export
                                 │
                   环境探测 / Platform Check (isTauri)
                                 │
                 ┌───────────────┴───────────────┐
                 ▼                               ▼
       桌面端 (Tauri Native)                网页端 (Web Simulation)
       1. 提取 app_settings 里的            1. 提供 high-fidelity 模拟日志。
          FFmpeg 绝对路径配置值              2. 45s 内模拟渲染合并进度条。
       3. 合成 `.txt` Concat 分镜轨道         3. 读取时间线首个视频，提供 preview。
       4. 追加多轨道音频并开始转码 (Run)  
       5. 调用 Rust 导出物理大片:
          `compiled_output_1.mp4`
```

### 1. Dynamic Playlists Compilation
* Press `"Render Output"` to aggregate current `visual` videos and `audio` files into a temporal `concat_list.txt` play order.
* Safe, local native MP4 files write to host disks, instantly setting project `status` = 4 (completed) and mapping the video player for high-fidelity native playbacks.

### 2. Native FFmpeg Transcoding Subprocess
* Invokes Tauri's `run_ffmpeg_cmd` command, running local FFmpeg executions with fully-customized arguments, mixing multiple audio channels safely.

---

## 💎 Cover Art Architect & Dual-Inference Pipelines

```
                            Image Cover Generation Prompt
                                           │
                             ┌─────────────┴─────────────┐
                             ▼                           ▼
                    z-image-turbo               qwen-image-2512
                   (Turbo - 2.5s)              (Marble Detail - 10s)
                             │                           │
                             └─────────────┬─────────────┘
                                           ▼
                                 Tauri / Web Fallback
                             Ready to Write /cover/ files
```

### 1. Glassmorphism Backdrops
Dashboard tiles launch a floating background editor featuring advanced CSS-blur filters to simplify the drafting area.

### 2. Dual-Model Cover Engines
* **`z-image-turbo`**: Fast draft iterations yielding quick graphical outputs in under 2.5 seconds.
* **`qwen-image-2512`**: Heavy, cinematic, hyper-detailed renders, complete with typographic layout and movie-poster reflections.

### 3. Tauri Direct Writing
Converts raw responses to image files and saves them locally under physical `/cover/` structures, registering the filepath inside SQLite to defend the database from large text blobs.

---

> 🚪 **Back to Workspace**:
> [[EN-Home|Back to English Home]] | [[CN-Scenes-and-Workbenches|切换至中文文档]]
