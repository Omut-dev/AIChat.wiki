# 📌 AIChat — Milestones (Sprint 6 → Sprint 15)

**Baseline:** 374 tests · coverage 76.5% · 0 issues · 0 duplications · Sonar QG Passed  
**Full scenario:** 15 sprints · ~281–390h · release **v1.0.0-stable**

---

## Milestone 6 — Refactoring, P0 fixes, Error handling

**Status:** 🟡 Next  
**Duration:** ~36–51h  
**Goal:** Close P0 defects from code review, expand LLM error handling, decompose God-classes, close test gaps.

**Highlights:**
- `ErrorMessages.humanize` expanded: OOM (RAM/VRAM), context length, model busy, load failure, disk full, SSL, DNS.
- `Future.cancel(true)` → HTTP close verification (F3).
- `exportPdf` → try-with-resources + PDF validity test.
- Regression test for `submitStreamingRequest` race.
- `ServersRegistry`, `PromptsRegistry`, `ChatSearchController`, `ChatExportController`.
- HTML cache, `UserConfig` atomic save + debounce.
- Test gaps: `OllamaPing`, `AppDefaults`, `UserConfig`, `ChatScripts`, `AssetLoader`.

**Metrics after:** ~410 tests · coverage 80%+ · `ChatView` ~300 · `AppConfig` ~150.

---

## Milestone 7 — God-classes & fragile spots

**Status:** ⚪ Planned  
**Duration:** ~30–45h  
**Goal:** Reduce `ChatView` to ~150 LOC and `AppConfig` to ~100 LOC; remove fragile regex and ad-hoc parsing.

**Highlights:**
- `ChatView` → MVC (Presenter / ViewController / Toolbar / Input / Status / Theme / Hotkey).
- `OllamaHttpClient` extracted from `OllamaLlmService`.
- `AppConfig` → `SettingsResolver`.
- `submitStreamingRequest` → `CompletableFuture`.
- `UserConfig` → `PropertiesStore` + facade.
- `stripMarkdown` → CommonMark AST.
- `UrlParser.host` → null, `TranscriptJson` null-check.
- Low-hanging: `jdk.jsobject`, Sonar thresholds, release workflow (basic).

**Metrics after:** ~430 tests · coverage 82%+ · `ChatView` ~150 · `AppConfig` ~100.

---

## Milestone 8 — Model Manager & SQLite infrastructure

**Status:** ⚪ Planned  
**Duration:** ~18–26h  
**Goal:** Introduce model lifecycle management (list/pull/delete) and the SQLite foundation for persistence.

**Highlights:**
- F12: list available models in UI.
- F13: pull / delete / show model info.
- F14: load / unload / keep_alive.
- F20: SQLite infrastructure + schema migrations.

**Metrics after:** ~450 tests · coverage 84%+ · Model Manager works · SQLite ready.

---

## Milestone 9 — Chat persistence & SQLite config

**Status:** ⚪ Planned  
**Duration:** ~30–44h  
**Goal:** Persist chat history, replace `UserConfig` with SQLite, add UI for browsing past chats.

**Highlights:**
- F21: SQLite persistence of chat history.
- F24: UI list of past chats + loading.
- F22: SQLite-based replacement for `UserConfig`.
- F23: SQLite FTS5 full-text search.
- F19: model presets.
- `ChatStore` + `ChatStoreTest`.

**Metrics after:** ~480 tests · coverage 85%+ · chats persist · FTS5 works.

---

## Milestone 10 — Multi-chat, Dual-LLM & polish

**Status:** ⚪ Planned  
**Duration:** ~38–54h (split into 10a + 10b)  
**Goal:** Deliver the two flagship UX features (multi-chat, dual-LLM side-by-side) and close remaining Medium/Low items from the feature backlog.

**Highlights:**
- F25: multi-chat (several chats in parallel).
- F26: dual-LLM (compare two models side-by-side).
- F1: prompt presets.
- F3: multi-line input.
- F4: token counting.
- F5: copy as Markdown / JSON.
- F6: auto-scroll toggle.
- F7: i18n (ru/en).
- F8: advanced search (regex / whole word).
- F9: bookmarks / pinned messages.
- F10: conversation branching.
- F11: hotkeys customization.

**Metrics after:** ~500 tests · coverage 85%+ · multi-chat + dual-LLM live.

---

## Milestone 11 — Audio (STT, TTS, push-to-talk)

**Status:** ⚪ Planned  
**Duration:** ~22–32h  
**Goal:** Local speech-to-text via Whisper, text-to-speech playback, and push-to-talk input.

**Highlights:**
- F30: Whisper STT (local).
- F31: TTS playback (Piper / Coqui).
- F32: push-to-talk voice input.
- `WhisperClient` + `WhisperClientTest`.

**Metrics after:** ~520 tests · coverage 85%+ · audio input/output works.

---

## Milestone 12 — Function calling, MCP, Vision & Thinking

**Status:** ⚪ Planned  
**Duration:** ~38–54h (split into 12a + 12b)  
**Goal:** Add extended LLM capabilities: tools, Model Context Protocol, image inputs, reasoning traces, and JSON mode.

**Highlights:**
- F33: function calling / tools.
- F34: MCP servers.
- F38: vision (llava, gemma).
- F35: MCP UI (add / remove / enable).
- F36: MCP resources (local files / folders).
- F39: thinking mode (deepseek-r1, qwen3).
- F40: structured output / JSON mode.
- F37: MCP prompts.

**Metrics after:** ~560 tests · coverage 86%+ · tools + MCP + vision + thinking + JSON mode live.

---

## Milestone 13 — Agent mode & tool-use history

**Status:** ⚪ Planned  
**Duration:** ~22–32h  
**Goal:** Let the model autonomously execute tasks using tools and MCP, and surface the tool-use trace to the user.

**Highlights:**
- F43: agent mode (autonomous execution).
- `AgentExecutor` + `AgentExecutorTest`.
- F42: tool-use history.
- `AgentSettingsDialog`.

**Metrics after:** ~580 tests · coverage 86%+ · agent mode works.

---

## Milestone 14 — Multi-modal, Agent sandbox & v1.0.0-beta

**Status:** ⚪ Planned  
**Duration:** ~34–52h (split into 14a + 14b)  
**Goal:** Finalize full-scenario features (multi-modal prompts, agent sandbox), publish **v1.0.0-beta**, ship docs and basic TestFX.

**Highlights:**
- `AgentSandbox` (FS / command / timeout restrictions).
- `AgentSettingsDialog` (allowed tools & directories).
- F41: multi-modal prompts (image + text + audio).
- CI: `release.yml` on `v*` tags — jar + sources + checksums.
- `CHANGELOG.md` + semver strategy (`1.0.0-beta`).
- `README.md` + `SECURITY.md`.
- TestFX setup + 2–3 smoke tests.
- GitHub Release **v1.0.0-beta**.

**Metrics after:** ~600 tests · coverage 86%+ · **v1.0.0-beta** released.

---

## Milestone 15 — Release hardening & v1.0.0-stable

**Status:** ⚪ Planned  
**Duration:** ~33–54h (split into 15a + 15b)  
**Goal:** Turn `v1.0.0-beta` into `v1.0.0-stable`: native installers for Windows/macOS/Linux, auto-update, optional code signing.

**Highlights:**
- `jpackage` installers: Windows (`.msi` / `.exe`), macOS (`.dmg` / `.pkg`), Linux (`.deb` / `.rpm` / AppImage).
- CI: `release.yml` builds installers on all 3 OS.
- Auto-update: GitHub Releases API version check.
- Auto-update: download + install (with user confirmation).
- Opt-in update check on startup (Settings).
- Code signing (Windows / macOS) — if certificates available.
- GitHub Release **v1.0.0-stable**.
- Update `README.md` with installer links and install instructions.
- `CHANGELOG.md` finalized for `1.0.0-stable`.
- (Low) Full TestFX UI coverage, `SECURITY.md`, release notes.

**Metrics after:** ~610 tests · coverage 86%+ · **v1.0.0-stable** released with installers for 3 OS.

---

## 📊 Milestones at a glance

| # | Title | Duration | Status | Key outcome |
|---|---|---|---|---|
| 6 | Refactoring, P0 fixes, Error handling | 36–51h | 🟡 Next | P0 closed · `ErrorMessages` expanded |
| 7 | God-classes & fragile spots | 30–45h | ⚪ Planned | `ChatView` ~150 · `AppConfig` ~100 |
| 8 | Model Manager & SQLite infrastructure | 18–26h | ⚪ Planned | Models manageable · SQLite ready |
| 9 | Chat persistence & SQLite config | 30–44h | ⚪ Planned | Chats persist · FTS5 |
| 10 | Multi-chat, Dual-LLM & polish | 38–54h | ⚪ Planned | Flagship UX features |
| 11 | Audio (STT, TTS, push-to-talk) | 22–32h | ⚪ Planned | Voice I/O works |
| 12 | Function calling, MCP, Vision & Thinking | 38–54h | ⚪ Planned | Extended LLM capabilities |
| 13 | Agent mode & tool-use history | 22–32h | ⚪ Planned | Autonomous agent works |
| 14 | Multi-modal, Agent sandbox & v1.0.0-beta | 34–52h | ⚪ Planned | **beta** released |
| 15 | Release hardening & v1.0.0-stable | 33–54h | ⚪ Planned | **stable** with installers |

---

## 🎯 Key release milestones

| Milestone | After sprint | Outcome |
|---|---|---|
| **MVP+** | 8 | P0 closed, God-classes reduced, Model Manager + SQLite foundation |
| **Medium** | 10 | Multi-chat, Dual-LLM, i18n, presets, FTS5 |
| **Feature-complete** | 13 | Audio, tools, MCP, vision, thinking, JSON mode, agent mode |
| **Beta** | 14 | Multi-modal, agent sandbox, `v1.0.0-beta` |
| **Stable** | 15 | Installers × 3 OS, auto-update, signing, `v1.0.0-stable` |

---

## 📌 Out of scope (intentionally)

- Cloud LLMs (OpenAI, Anthropic) — the project is offline by design.
- Mobile (Android / iOS).
- Web version.
- Multi-user mode.
- Telemetry — off by default, opt-in only if ever added.