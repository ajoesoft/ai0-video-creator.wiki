# SQLite Database Architecture, 11-Step Self-Healing Migration & Persistence Rollback (English Edition)

`ai0-video-creator` integrates an exceptionally robust local storage schema. When running within the native desktop container (Tauri), it spawns a highly optimized, embedded **SQLite relational transaction backend**. When operating in Web Preview simulation mode, database workflows gracefully pivot to asynchronous **LocalStorage or IndexedDB engines**. Below is the physical layout of our data store and its automated self-healing procedures:

---

## 🏗️ Relational Database Schema Layout

Upon cold start of the Tauri app, the Rust process aligns schema initializations. Three database tables maintain the structural record states:

### 1. `video_projects` (Video Projects Main Table)
Hosts primary lifecycle records for short video, story, dialogue, and vocabulary projects, capturing prompts, thumbnails, timestamps, overall completion status, and custom paths.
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

### 2. `vocabulary` (Vocabulary Scene Sub-table)
Specifically couples with the language-learning vocabulary `word` scenes, storing searching keywords, phonetic alphabets, context translations, and direct mappings to physical speech or image files. Children items perform level deletions (CASCADE) automatically when deleting parent items.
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

### 3. `app_settings` (Global App Settings Key-Value Table)
A central key-value database tracking host config variables, custom python binary anchors (`python_path`), **custom FFmpeg paths (`ffmpeg_path`)**, CUDA threads limits, and large JSON strings representing backup copies of existing projects.
```sql
CREATE TABLE IF NOT EXISTS app_settings (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

## 🔄 11-Step Migration Pipeline

To safeguard user data and maintain backward compatibility during software updates, the application implements an robust 11-stage sequence inside `src-tauri/src/lib.rs`:

1. **Migration 1 (`initial_setup`)**: Sets up the baseline projects block directory.
2. **Migration 2 (`add_scene_columns`)**: Appends the multi-scene tag metadata.
3. **Migration 3 (`create_scene_tables`)**: Initializes prompt timelines and scene configuration tables.
4. **Migration 4 (`add_vocabulary_table`)**: Introduces the comprehensive lexicon lookup schema.
5. **Migration 5 (`add_settings_table`)**: Spawns the central Key-Value properties table.
6. **Migration 6 (`add_project_path_column`)**: Integrates discrete directories logic with custom paths tracking.
7. **Migration 7 (`support_video_translation_scene`)**: Integrates dedicated nodes for foreign video subtitle alignments.
8. **Migration 8 ~ 11 (Tuning Phases)**: Ensures perfect table mutations with no lockouts across updates on old systems.

---

## 🔮 Cross-Platform Physical Database Resolve

To protect storage directories from untrusted relative locations (CWD), our Rust engine resolves locations through native standard environments:

* **Windows OS**:
  Reads `%APPDATA%` and maps database under `APPDATA/site.ai0.videoCreator/main.db`.
* **macOS Apple Systems**:
  Resolves `$HOME` and targets directory `~/Library/Application Support/site.ai0.videoCreator/main.db`.
* **Linux Desktop Systems**:
  Maps files to standard user share zone `~/.local/share/site.ai0.videoCreator/main.db`.

---

## 🛠️ SQLite Auto-Healing on Load Failure

If Tauri hits **"SQLite Schema Mismatch"**, database locking issues, or block schema hash mismatches, the application triggers a **two-phase physical self-healing procedure**:

```
                    ┌───────────────────────────────┐
                    │  数据库加载错误! (migration)   │
                    │   Database Loading Failure!   │
                    └───────────────┬───────────────┘
                                    │
                               自动捕获触发
                                    │
                  ┌─────────────────┴─────────────────┐
                  ▼                                   ▼
       第一阶段：AppLocalData 自愈                       第二阶段：AppData 灾备自愈
     Phase 1: AppLocalData Repair                  Phase 2: AppData Emergency Repair
      使用 `tauri-plugin-fs` 移除                  若 Phase 1 失败，彻底爆破物理文件
     "AppLocalData/main.db" 物理文件               "AppData/main.db"，再次加载
      随后自动重新拉起 `load()` 重建                 无痕洗牌刷新重建 SQL 空库
```

Once rebuilt, the app loads instantly with fresh, empty tables, saving users from black-screen freezes. Unsaved or legacy objects can also fetch and restore safe backups from the dual-channel `LocalStorage` cache.

---

> 🚪 **Back to Workspace**:
> [[EN-Home|Back to English Home]] | [[CN-Database-and-Migration|切换至中文文档]]
