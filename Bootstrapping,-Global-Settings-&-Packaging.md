# Development, Build, and Hardware Deployment Guide (English Edition)

This document serves as an exhaustive guide for engineers. It covers how to set up local workspaces, align Tauri and Rust pipelines (e.g., Python interpreters and newly established **FFmpeg media rendering engines**), optimize local neural inference steps (such as CUDA devices), and extract structured diagnostic logs to pinpoint run-time exceptions.

---

## 🛠️ Prerequisites

Before launching local builds or initiating active developments, please ensure your system has the following requirements:

1. **Node.js**: Strongly recommended **v18+ LTS** for building and serving the React frontend. Run `node -v` to verify.
2. **Rust & Cargo (Required for native desktop bundling)**:
   * Tauri v2 relies on a reliable Rust compiler and Cargo toolchain. Please refer to the [Tauri v2 Installation Prerequisites Support Docs](https://v2.tauri.app/start/prerequisites/) for your operating system (includes MSVC Build Tools on Windows, Apple developer command tools on macOS, or WebKitGTK headers on Linux).
3. **SQLite3 Running Engine**: Tauri compiles SQLite interfaces natively, but downloading a visual utility (like DB Browser for SQLite) is highly recommended for reading the physical SQL files mapped under AppData.
4. **FFmpeg Media Binaries**: Local video compositions heavily rely on a local copy of FFmpeg tools. Ensure `ffmpeg` is available on your local system path, or assign its absolute folder coordinate in our Settings dashboard.

---

## 🏗️ Getting Started & Cold Starts

### 1. NPM Install
```bash
npm install
```

### 2. Local Run Modes
The launch script operates in two main flows—sandboxed browser representation and fully native OS desktop container:

* **Mode A: Lightweight Web Server (Vite SPA Sandbox)**
  ```bash
  npm run dev
  ```
  * *Under the Hood*: Boots a typical SPA server. Database state fallbacks to browser-level [[EN-Database-and-Migration|LocalStorage/IndexedDB]], mimicking native operations and disk folders writing with high-speed mock triggers.
* **Mode B: Native Desktop Engine (Tauri Dev)**
  ```bash
  npm run tauri dev
  ```
  * *Under the Hood*: Boots the Vite server and compiles Rust background architectures synchronously. Direct access to your local filesystem through `tauri-plugin-fs`, hardware GPU checks, system dialog file pickers, and physical sqlite databases will be unlocked.

---

## ⚙️ Hardware Tuning & High-Level Configurations

The Global Settings workbench offers robust controls to customize host performance metrics. These configurations persist within the `app_settings` SQLite table:

### 1. Python Path Anchors
Because local Wav2Lip mouth syncs and ComfyUI workflows rely on a local python runtime, creators can bind custom interpreter paths directly (e.g., `C:\Python310\python.exe` or relative virtual environments links under `venv/Scripts/python`). Users and developers can click **"Browse"** to launch native system file prompts safely.

### 2. COMPILER: Custom FFmpeg Paths & Build Detections
* A dedicated **FFmpeg Engine Card** handles local parameters.
* Users can map standard system variables (just search "ffmpeg") or manually browse and anchor absolute directories (e.g., `C:\FFmpeg\bin\ffmpeg.exe`).
* The system invokes Tauri's `get_ffmpeg_version` command to run child threads parsing `ffmpeg -version` details, providing descriptive compilation flags and platform configurations directly on screen.

### 3. CUDA GPU Allocations
* Assign specific physical GPU indexes (e.g., `0` for primary graphics cards or `1` for secondary compute coprocessors).
* The controller defines `CUDA_VISIBLE_DEVICES` on python sub-process launch, protecting desktop cards from memory allocation overshoots.

### 4. Parallel Workloads Boundaries
* Limits maximum concurrent TTS, image diffusion, or motion tasks (defaults to `6`) to avoid overloading system CPUs.

---

## 📝 Diagnostic Logs Architecture

The system compiles comprehensive background diagnostic metrics inside Rust controllers.

### 1. Structured Logging Setup
We leverage structured `tauri-plugin-log` integrations to echo events to terminals while simultaneously dumping logs locally:
```rust
tauri::Builder::default()
    .plugin(
        tauri_plugin_log::Builder::new()
            .target(tauri_plugin_log::Target::new(
                tauri_plugin_log::TargetKind::Folder {
                    path: std::path::PathBuf::from("./logs"),
                    file_name: None,
                },
            ))
            .level(log::LevelFilter::Info)
            .build(),
    )
```

### 2. Physical Log Artifacts
* **Storage Location**: Logs write under the `./logs/` folder relative to the execution root, separated by calendar dates.
* **Key Indicators**:
  * **Unified DB Path Info**: Tracks database booting directories: `Using unified database URL`
  * **Ollama Connection Checking**: Records local network heartbeat logs or timeouts.
  * **ComfyUI WebSocket Engine Frames**: Handshake tracking on WebSocket port 8188.
  * **Tauri Dialog / FFmpeg Error Logs**: Captures subprocess errors, python exceptions, and file locks.

---

## 📦 Production Builds Distribution

To distribute client builds, trigger the compile pipeline:

```bash
npm run tauri build
```

Cargo compresses and packages optimized files with fast executable configurations:
* **Windows**: Yields secure `.msi` assets or standalone `.exe` binaries.
* **macOS Apple Systems**: Bundles relocatable `.dmg` or `.app` mounts (supporting universal binaries architectures).
* **Linux**: Outputs `.deb` or `.rpm` packages.

---

> 🚪 **Back to Workspace**:
> [[EN-Home|Back to English Home]] | [[CN-Development-and-Build|切换至中文文档]]
