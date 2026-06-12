# SQLite 数据库架构、11 步自愈迁移与持久化回退

`ai0-video-creator` 设计了一套高度健壮的本地数据管理体系。在 Tauri 环境下运行本软件时，系统会唤醒内嵌的高效 **SQLite 关系型数据库**，而在 Web Preview 模式中，系统则会自动将全部读写降级为基于异步包装的 **LocalStorage 或 IndexedDB 模型**。下面是该持久化方案的物理大图与其高可靠自愈机制：

---

## 🏗️ 数据库实体表物理模型 (Database Relational Schema)

在 Tauri 应用冷启动时，Rust 主进程会将本地数据库与迁移文件关联。数据库中包含以下三张核心角色表，各表职责定义契约如下：

### 1. `video_projects` （项目元数据主表）
管理全部视频及卡片项目的生命周期。包含了镜头配置、样式模板、项目路径和封面元数据。
```sql
CREATE TABLE IF NOT EXISTS video_projects (
    project_uuid TEXT PRIMARY KEY,
    project_name TEXT NOT NULL,
    project_prompt TEXT,
    cover_image_path TEXT,
    create_time INTEGER NOT NULL,
    update_time INTEGER NOT NULL,
    project_status INTEGER NOT NULL DEFAULT 0,
    scene_type TEXT DEFAULT 'short_video' CHECK (scene_type IN ('short_video', 'story', 'dialogue', 'word', 'video_translation')),
    scene_config_id INTEGER,
    template_id INTEGER,
    project_path TEXT
);
```

### 2. `vocabulary` （单词与学习卡片字典子表）
专门服务于 `word` 学科场景，包含了国际音标、混合检索索引。此表物理外键强依赖于 `video_projects` 的 uuid，并在父项删除时执行级联删除（CASCADE）。
```sql
CREATE TABLE IF NOT EXISTS vocabulary (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    project_uuid TEXT NOT NULL,
    word TEXT NOT NULL,
    audio_path TEXT,
    index_char TEXT,
    example TEXT,
    image_path TEXT,
    phonetic_symbols TEXT,
    chinese_definition TEXT,
    data TEXT,
    prompt TEXT,
    video_path TEXT,
    ltx23_prompt TEXT,
    t2v_prompt TEXT,
    qwen_image_prompt TEXT,
    category TEXT,
    script TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    status INTEGER DEFAULT 1,
    chinese TEXT,
    FOREIGN KEY (project_uuid) REFERENCES video_projects(project_uuid) ON DELETE CASCADE
);
```

### 3. `app_settings` （全局键值型环境表）
用于保存软件偏好设定、本地 python 二进制包路径、CUDA 配置及 Web 环境降级时的本地项目大字段备份数据。
```sql
CREATE TABLE IF NOT EXISTS app_settings (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

## 🔄 数据库迁移全图景（11 步平滑升级管线）

为保证用户在无损更新软件时的旧数据兼容，防止发生字段锁死，应用在 `lib.rs` 中配备了 11 步顺序迁移生命周期：

1. **Migration 1 (`initial_setup`)**: 创制空项目结构，规范创作者的单视频元数据。
2. **Migration 2 (`add_scene_columns`)**: 丰富视频项目维度，追加 `scene_type` 类属性。
3. **Migration 3 (`create_scene_tables`)**: 创制辅助的 `scene_config` 与角色台词列表。
4. **Migration 4 (`add_vocabulary_table`)**: 特化引入 `vocabulary` 表，支持外语词典。
5. **Migration 5 (`add_settings_table`)**: 注册 `app_settings` Key-Value 单表空间。
6. **Migration 6 (`add_project_path_column`)**: 在项目主表新增 `project_path`，支持自选目录持久化同步。
7. **Migration 7 (`support_video_translation_scene`)**: 引进 `video_translation` 字幕译配类型。
8. **Migration 8 ~ 11 (`fix_video_projects_translation` 等微调序列)**: 解决在运行旧版 Tauri SQL 时因 SQLite 约束变迁导致的表结构冲突，完成了旧项目向最新架构的安全融合。

---

## 🔮 动态数据库路径 resolve (Unified Platform Storage)

在 Rust 物理层中，为了彻底避免数据包保存在不受信任的当前运行目录（CWD），系统使用精妙、符合操作系统标准的安全统一路径加载机制：

* **Windows OS / 微软环境**：
  读取 `%APPDATA%` 并创建目录路径 `APPDATA/site.ai0.videoCreator/main.db`
* **macOS / 苹果环境**：
  读取宿主的 `$HOME` 环境，放置在 `~/Library/Application Support/site.ai0.videoCreator/main.db`
* **Linux / 通用环境**：
  放置于用户本地共享区 `~/.local/share/site.ai0.videoCreator/main.db`

在 Rust (`src-tauri/src/lib.rs`) 中有完美的对应底层实现：
```rust
fn get_db_file_path() -> Result<String, String> {
    let app_dir = if cfg!(target_os = "windows") {
        let appdata = std::env::var("APPDATA")...
        std::path::PathBuf::from(appdata).join("site.ai0.videoCreator")
    } else ...
    // 自适应平台获取，并使用 mkdir_p 递归构建物理存储目录
}
```

---

## 🛠️ 数据迁移冲突自愈模块 (SQLite Auto-Healing on Lock/Discrepancy)

在日常使用桌面版 Tauri 时，当遭遇 **"SQLite Schema Mismatch"**（特别是遭遇 `(code: 5) database is locked`）或者是迁移文件哈希损坏冲突时，前端 `getDb()` 将在检测到特异性捕获标志发生后，**自动触发 2 段物理底层自我修复（Self-Healing）逻辑**：

```
                    ┌───────────────────────────────┐
                    │  数据库加载错误! (migration)   │
                    └───────────────┬───────────────┘
                                    │
                               自动触发捕获
                                    │
                  ┌─────────────────┴─────────────────┐
                  ▼                                   ▼
      【 第一阶段：AppLocalData 自愈 】         【 第二阶段：AppData 自愈 】
     系统使用 `tauri-plugin-fs` 移除       如 LocalData 失败，调用 remove 移除
    "AppLocalData/main.db" 物理文件，      "AppData/main.db" 物理旧文件，
     随后自动重新拉起 `load()` 重建。        再次拉起 `load()` 静默无痕洗牌。
```

自愈成功后，应用数据库将完全进入一干二净的空状态，避免客户端冷启动黑屏或卡死，保障极客和正常用户的顺畅使用。在自愈和刷新过程中，未写入 SQLite 主表的旧条目由于采用了 LocalStorage 双轨道存储机制，前台会自动恢复在 `app_settings` 中封包保存的数据段，保证了数据资产的高抗毁性。

---

## 💾 浏览器双轨回退与大型字段备份 (Browser Hybrid Fallback)

如果前端检测到不是工作在桌面模式下：
```typescript
const isTauri = typeof window !== 'undefined' && !!(window as any).__TAURI_INTERNALS__;
```

它将启动对 **`LOCAL_STORAGE_KEY`** (`ai_video_projects_fallback`) 的监听，利用优雅的 `Promise` 包装在 Web 沙箱中接管 `getLocalStorageProjects()` 以及后向同步。

同时，在 Tauri 物理形态下，**这套回退并非无缝抛弃**。在每一次由于调用 `saveLocalStorageProjects` 写入卡片数据或项目变动时，系统在把结构化数据归置到 SQLite 的 `video_projects` 与 `vocabulary` 关系表以外，还会额外把全量项目以富 JSON 串的形式更新存储至 `app_settings` 表（`key = LOCAL_STORAGE_KEY`），使本应用既支持强类型表格查询，又支持文档级别的备份回溯。
