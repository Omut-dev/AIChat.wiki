# 🗓 Полный план спринтов AIChat (обновлённый)

**Дата:** 2026-11-15  
**Baseline:** 374 теста · coverage 76.5% · 0 issues · 0 duplications · Sonar QG Passed  
**Текущая позиция:** Sprint 5 закрыт, Sprint 6 — следующий.  
**Full-сценарий:** 15 спринтов · ~280–370ч · релиз **v1.0.0-stable**.

---

## 📊 Сводная таблица всех 15 спринтов

| # | Тема | Оценка | Статус | Ключевые метрики |
|---|---|---|---|---|
| **1** | Bootstrap: JavaFX, WebView, basic chat | — | ✅ Closed | — |
| **2** | LLM integration (LangChain4j + Ollama) | — | ✅ Closed | — |
| **3** | Settings, themes, model switching | — | ✅ Closed | — |
| **3.5** | Streaming cancel research | — | ✅ Closed | F3 → бэклог |
| **4** | Export (.md, .json, .html, .pdf) + Search | — | ✅ Closed | 350 тестов · 42.9% |
| **5** | Tech debt: тесты, race fix, hygiene | — | ✅ Closed | 374 теста · 76.5% |
| **6** | Refactoring + P0 + ErrorMessages + тестовые дыры | 36–51ч | 🟡 NEXT | ~410 · 80%+ |
| **7** | God-классы до ~150 строк + хрупкие места + Low-хвосты | 30–45ч | ⚪ Planned | `ChatView` ~150 |
| **8** | Model Manager + SQLite infrastructure | 18–26ч | ⚪ Planned | Persist готов |
| **9** | Persist history + SQLite config + UI past chats | 30–44ч | ⚪ Planned | Multi-chat ready |
| **10** | FTS5 + Multi-chat + Dual-LLM + Medium/Low polish | 38–54ч | ⚪ Planned | FTS5 · Dual-LLM |
| **11** | Audio: STT + TTS + push-to-talk | 22–32ч | ⚪ Planned | Voice работает |
| **12** | Function calling + MCP + Vision + Thinking + JSON mode | 38–54ч | ⚪ Planned | MCP работает |
| **13** | Agent mode + Tool-use history | 22–32ч | ⚪ Planned | Agent работает |
| **14** | Multi-modal + Agent Sandbox + Release v1.0.0-beta + Docs | 34–52ч | ⚪ Planned | **beta** |
| **15** | Release hardening: installers × 3 ОС + auto-update + signing | 33–54ч | ⚪ Planned | **v1.0.0-stable** |

**Итого Full-сценарий:** ~281–390ч (15 спринтов).

---

## 🎯 Ключевые вехи

| Веха | После спринта | Что достигнуто |
|---|---|---|
| **MVP+** | Sprint 8 | P0 закрыты, God-классы разгружены, Model Manager + SQLite |
| **Medium** | Sprint 10 | RAG, Multi-chat, Dual-LLM, i18n, presets |
| **Beta** | Sprint 14 | Agent mode, MCP, Vision, Thinking, installer beta |
| **Stable** | Sprint 15 | Installers × 3 ОС, auto-update, signing, **v1.0.0-stable** |

---

## 🟢 Sprint 1 — Bootstrap (Closed)

JavaFX + WebView каркас, `ChatSession`, `ChatDispatcher`, `chat.html` / `chat.js` / `chat.css`, `AiChatApp`, `Launcher`.

---

## 🟢 Sprint 2 — LLM integration (Closed)

`LlmService` + `OllamaLlmService`, `StreamingCallback`, `askStreaming`, `ErrorMessages`, `ChatSession.send` / `cancelCurrentRequest`, Markdown через CommonMark.

---

## 🟢 Sprint 3 — Settings, themes, models (Closed)

`AppConfig` + `AppDefaults` + `UserConfig`, `AppSettings`, `SettingsDialog`, 4 темы, `switchModel` / `listModels` / `isAvailable`.

---

## 🟢 Sprint 3.5 — Streaming cancel research (Closed)

`Future.cancel(true)`, `cancelNote`, `onRequestCancelled`. F3 → бэклог.

---

## 🟢 Sprint 4 — Export / Search (Closed)

`ChatExporter` (`.md`, `.json`, `.html`, `.pdf`), `ChatSearchService`, search UI. Coverage 41.3% → 42.9%, 350 тестов.

---

## 🟢 Sprint 5 — Tech debt (Closed)

`OllamaLlmServiceTest` (`StubHttpServer` на `ServerSocket`), `UrlParser` унификация, `askStreaming` тесты, flaky fix, prompt refresh, race fix (#55), drop `jdk.httpserver` (#34). Coverage 69.9% → 76.5%, 374 теста.

---

## 🟡 Sprint 6 — Refactoring + P0 + ErrorMessages (NEXT)

**Цель:** P0-фиксы, расширение `ErrorMessages`, разгрузка God-классов, тестовые дыры.  
**Оценка:** ~36–51ч.

### 🔴 High

| # | Задача | Оценка |
|---|---|---|
| 6.0 | Расширить `ErrorMessages.humanize` (OOM RAM/VRAM, context, busy, load-failed, disk-full, SSL, DNS) + `log.error` | 2–3ч |
| 6.1 | Тест `Future.cancel(true)` → закрывает HTTP? | 2–3ч |
| 6.2 | F3: streaming cancel через HTTP close (если 6.1 покажет утечку) | 4–6ч |
| 6.3 | `exportPdf` → try-with-resources + T-PDF | 2–3ч |
| 6.4 | Regression-тест race `submitStreamingRequest` | 1–2ч |

### 🟡 Medium

| # | Задача | Оценка |
|---|---|---|
| 6.5 | `ServersRegistry` — CRUD servers из `AppConfig` | 3–4ч |
| 6.6 | `PromptsRegistry` — CRUD prompts из `AppConfig` | 3–4ч |
| 6.7 | `ChatSearchController` — search из `ChatView` | 3–4ч |
| 6.8 | `ChatExportController` — export из `ChatView` | 2–3ч |
| 6.9 | HTML-кэш в `TranscriptJson` по `messageId` | 3–4ч |
| 6.10 | `UserConfig.save` — atomic move + debounce | 3–4ч |

### 🟢 Low

| # | Задача | Оценка |
|---|---|---|
| 6.11–6.18 | Dirty-flag, кэш лямбд, тестовые дыры (`OllamaPing`, `AppDefaults`, `UserConfig`, `ChatScripts`, `AssetLoader`, `ChatExporter` edge cases) | 10–14ч |
| 6.19–6.21 | `pom.xml` jackson-databind, `chat.html` `lang="en"`, `README` markdown | 1.5ч |

---

## ⚪ Sprint 7 — God-классы + хрупкие места + Low-хвосты

**Цель:** `ChatView` ~300 → ~150, `AppConfig` ~150 → ~100, убрать хрупкие regex.  
**Оценка:** ~30–45ч.

### 🔴 High

| # | Задача | Оценка |
|---|---|---|
| 7.1 | `ChatView` → MVC (Presenter / ViewController / Toolbar / Input / Status / Theme / Hotkey) | 8–12ч |
| 7.2 | `OllamaHttpClient` — `isAvailable` / `listModels` / `ping` | 4–6ч |

### 🟡 Medium

| # | Задача | Оценка |
|---|---|---|
| 7.5 | `AppConfig` → `SettingsResolver` | 3–4ч |
| 7.6 | `submitStreamingRequest` → `CompletableFuture` | 2–3ч |
| 7.7 | `UserConfig` → `PropertiesStore` + facade | 3–4ч |
| 7.8 | `RequestBuilder` public API + boundary-тесты | 2–3ч |
| 7.9 | `UrlParser.host` → null | 1–2ч |
| 7.10 | `TranscriptJson.toJson` — null-check | 0.5ч |

### 🟢 Low

| # | Задача | Оценка |
|---|---|---|
| 7.11 | `stripMarkdown` через CommonMark AST | 4–6ч |
| 7.12 | `OllamaPing.countOccurrences` → Jackson | 1–2ч |
| 7.13 | `requestRebuild` — убрать `AtomicBoolean` | 0.5ч |
| 7.14 | `AssetLoader` — комментарий / Caffeine | 1–2ч |
| 7.15 | `ChatJsBridge.deleteMessage` — blank-check | 0.5ч |
| 7.16 | `openTagsConnection` — `Accept: application/json` | 0.5ч |
| 7.17 | `jdk.jsobject` deprecation fix | 1–2ч |
| 7.18 | Sonar QG thresholds tuning | 1–2ч |
| 7.19 | Release workflow на тег `v*` (базовый) | 3–4ч |

---

## ⚪ Sprint 8 — Model Manager + SQLite infrastructure

**Цель:** управление моделями + инфраструктура SQLite.  
**Оценка:** ~18–26ч.

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 8.1 | F12: список доступных моделей в UI | 4–6ч | 🔴 High |
| 8.2 | F13: pull / delete / show info | 6–8ч | 🔴 High |
| 8.3 | F14: load / unload / keep_alive | 4–6ч | 🟡 Medium |
| 8.4 | F20: SQLite infrastructure + миграции | 4–6ч | 🔴 High |

---

## ⚪ Sprint 9 — Persist history + SQLite config + UI past chats

**Цель:** persist истории, замена `UserConfig`, UI прошлых чатов.  
**Оценка:** ~30–44ч.

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 9.1 | F21: SQLite persist истории чатов | 8–12ч | 🔴 High |
| 9.2 | F24: UI список прошлых чатов + загрузка | 6–8ч | 🔴 High |
| 9.3 | F22: SQLite замена `UserConfig` | 6–8ч | 🔴 High |
| 9.4 | F23: SQLite FTS5 поиск | 6–8ч | 🟡 Medium |
| 9.5 | F19: Model presets | 3–4ч | 🟡 Medium |
| 9.6 | `ChatStore` + `ChatStoreTest` | 6–8ч | 🟡 Medium |

---

## ⚪ Sprint 10 — FTS5 + Multi-chat + Dual-LLM + Medium/Low

**Цель:** крупные фичи из Wiki.  
**Оценка:** ~38–54ч (разбить на 10a + 10b).

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 10.1 | F25: Multi-chat | 8–12ч | 🔴 High |
| 10.2 | F26: Dual-LLM | 10–14ч | 🔴 High |
| 10.3 | F1: Presets для system prompt | 2–3ч | 🟡 Medium |
| 10.4 | F3: Multi-line input | 3–4ч | 🟢 Low |
| 10.5 | F4: Token counting | 4–6ч | 🟢 Low |
| 10.6 | F5: Copy as Markdown / JSON | 1–2ч | 🟢 Low |
| 10.7 | F6: Auto-scroll toggle | 2–3ч | 🟢 Low |
| 10.8 | F7: i18n (ru/en) | 4–6ч | 🟢 Low |
| 10.9 | F8: Advanced search | 4–6ч | 🟢 Low |
| 10.10 | F9: Bookmarks / pinned | 3–4ч | 🟢 Low |
| 10.11 | F10: Branching диалога | 8–12ч | 🟡 Medium |
| 10.12 | F11: Hotkeys customization | 3–4ч | 🟢 Low |

---

## ⚪ Sprint 11 — Audio

**Цель:** голосовой ввод и озвучка.  
**Оценка:** ~22–32ч.

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 11.1 | F30: Whisper STT | 8–12ч | 🔴 High |
| 11.2 | F31: TTS озвучка | 6–8ч | 🔴 High |
| 11.3 | F32: Push-to-talk | 4–6ч | 🟡 Medium |
| 11.4 | `WhisperClient` + `WhisperClientTest` | 5–7ч | 🟡 Medium |

---

## ⚪ Sprint 12 — Function calling + MCP + Vision + Thinking + JSON mode

**Цель:** расширенные возможности LLM.  
**Оценка:** ~38–54ч (разбить на 12a + 12b).

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 12.1 | F33: Function calling / tools | 8–12ч | 🔴 High |
| 12.2 | F34: MCP-серверы | 10–14ч | 🔴 High |
| 12.3 | F38: Vision (llava, gemma) | 6–8ч | 🔴 High |
| 12.4 | F35: MCP UI | 4–6ч | 🟡 Medium |
| 12.5 | F36: MCP resources | 6–8ч | 🟡 Medium |
| 12.6 | F39: Thinking mode | 4–6ч | 🟡 Medium |
| 12.7 | F40: JSON mode | 4–6ч | 🟡 Medium |
| 12.8 | F37: MCP prompts | 3–4ч | 🟢 Low |

---

## ⚪ Sprint 13 — Agent mode + Tool-use history

**Цель:** автономное выполнение задач.  
**Оценка:** ~22–32ч.

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 13.1 | F43: Agent mode | 12–16ч | 🔴 High |
| 13.2 | `AgentExecutor` + `AgentExecutorTest` | 7–10ч | 🔴 High |
| 13.3 | F42: Tool-use history | 3–4ч | 🟡 Medium |
| 13.4 | `AgentSettingsDialog` | 2–3ч | 🟢 Low |

---

## ⚪ Sprint 14 — Multi-modal + Agent Sandbox + Release v1.0.0-beta + Docs

**Цель:** финальные фичи + релиз beta.  
**Оценка:** ~34–52ч (разбить на 14a + 14b).

### 🔴 High

| # | Задача | Оценка |
|---|---|---|
| 14.1 | `AgentSandbox` — ограничение ФС, команд, таймаутов | 3–4ч |
| 14.2 | `AgentSettingsDialog` — разрешённые tools / директории | 2–3ч |
| 14.3 | F41: Multi-modal prompts (image + text + audio) | 6–8ч |
| 14.4 | CI: `release.yml` на тег `v*` — jar + sources + checksums | 3–4ч |
| 14.5 | `CHANGELOG.md` + semver strategy (`1.0.0-beta`) | 2–3ч |

### 🟡 Medium

| # | Задача | Оценка |
|---|---|---|
| 14.6 | `README.md` + `SECURITY.md` | 2–3ч |
| 14.7 | TestFX setup + 2–3 smoke-теста | 8–12ч |
| 14.8 | `AgentExecutorTest` (если не в Sprint 13) | 3–4ч |
| 14.9 | GitHub Release **v1.0.0-beta** | 1–2ч |

### 🟢 Low

| # | Задача | Оценка |
|---|---|---|
| 14.10 | `jdk.jsobject` deprecation fix | 1–2ч |
| 14.11 | Sonar QG thresholds tuning | 1–2ч |
| 14.12 | `LICENSE` — проверить MIT | 0.5ч |
| 14.13 | Хвосты Sprint 13 | 4–8ч |

---

## ⚪ Sprint 15 — Release hardening: installers × 3 ОС + auto-update + signing

**Цель:** превратить **v1.0.0-beta** в **v1.0.0-stable**.  
**Оценка:** ~33–54ч (разбить на 15a + 15b).

### 🔴 High

| # | Задача | Оценка |
|---|---|---|
| 15.1 | `jpackage` installer для Windows (`.msi` / `.exe`) | 4–6ч |
| 15.2 | `jpackage` installer для macOS (`.dmg` / `.pkg`) | 4–6ч |
| 15.3 | `jpackage` installer для Linux (`.deb` / `.rpm` / AppImage) | 3–5ч |
| 15.4 | CI: расширить `release.yml` — installers под 3 ОС | 4–6ч |
| 15.5 | Auto-update: проверка версии через GitHub Releases API | 3–4ч |

### 🟡 Medium

| # | Задача | Оценка |
|---|---|---|
| 15.6 | Auto-update: скачивание + установка | 3–6ч |
| 15.7 | Проверка обновлений при старте (opt-in) | 2–3ч |
| 15.8 | Code signing (Windows / macOS) | 4–8ч |
| 15.9 | GitHub Release **v1.0.0-stable** | 1–2ч |
| 15.10 | Обновить `README.md` ссылками на installers | 1–2ч |
| 15.11 | `CHANGELOG.md` — финализировать `1.0.0-stable` | 0.5–1ч |

### 🟢 Low

| # | Задача | Оценка |
|---|---|---|
| 15.12 | TestFX: полное UI-покрытие | 8–12ч |
| 15.13 | Хвосты Sprint 14 | 4–8ч |
| 15.14 | `SECURITY.md` — финальная политика | 1–2ч |
| 15.15 | Release notes v1.0.0-stable | 1–2ч |

---

## 📌 Целевые метрики по спринтам

| Метрика | Sprint 5 | Sprint 6 | Sprint 7 | Sprint 8 | Sprint 9 | Sprint 10 | Sprint 11 | Sprint 12 | Sprint 13 | Sprint 14 | Sprint 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Тестов | 374 | ~410 | ~430 | ~450 | ~480 | ~500 | ~520 | ~560 | ~580 | ~600 | ~610 |
| Coverage | 76.5% | 80%+ | 82%+ | 84%+ | 85%+ | 85%+ | 85%+ | 86%+ | 86%+ | 86%+ | 86%+ |
| QG | Passed | Passed | Passed | Passed | Passed | Passed | Passed | Passed | Passed | Passed | Passed |
| `ChatView` | ~500 | ~300 | ~150 | ~150 | ~150 | ~200 | ~200 | ~250 | ~280 | ~280 | ~280 |
| `AppConfig` | ~450 | ~150 | ~100 | ~100 | ~100 | ~100 | ~100 | ~120 | ~140 | ~140 | ~140 |
| **Веха** | — | — | — | MVP+ | — | Medium | — | — | — | Beta | Stable |

---

## 🎯 Ключевые вехи (обновлённые)

| Веха | После спринта | Что достигнуто |
|---|---|---|
| **MVP+** | Sprint 8 | P0 закрыты, God-классы разгружены, Model Manager + SQLite infrastructure |
| **Medium** | Sprint 10 | RAG, Multi-chat, Dual-LLM, i18n, presets |
| **Full features** | Sprint 13 | Audio, Function calling, MCP, Vision, Thinking, JSON mode, Agent mode |
| **Beta** | Sprint 14 | Multi-modal, Agent Sandbox, jar release `v1.0.0-beta` |
| **Stable** | Sprint 15 | Installers × 3 ОС, auto-update, signing, `v1.0.0-stable` |

---

## 📌 Что не планируется

- Облачные LLM (OpenAI, Anthropic) — проект намеренно offline.
- Мобильная версия (Android / iOS).
- Веб-версия.
- Многопользовательский режим.
- Telemetry (по умолчанию off, если появится — opt-in).

---

## 📌 Итог

> **Full-сценарий AIChat = 15 спринтов · ~281–390ч · релиз v1.0.0-stable.**  
> **MVP+: 6–8 спринтов · ~80–125ч.**  
> **Medium: 6–10 спринтов · ~145–185ч.**  
> **Full: 6–15 спринтов · ~281–390ч.**

**Что осталось за пределами Full-сценария (post-release):**
- Полное TestFX-покрытие UI (15.12).
- Code signing, если сертификат появится.
- Release workflow для разных платформ installers (если 15.1–15.3 вручную).
- Telemetry opt-in (off by default).
- Плагины.