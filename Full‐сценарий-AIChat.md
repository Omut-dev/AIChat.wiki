# 🗓 Full-сценарий AIChat — все 14 спринтов

**Цель:** реализовать всё, что есть в Wiki Features, кроме явно исключённого («Не планируется»).  
**Baseline:** 374 теста · coverage 76.5% · 0 issues · Sonar QG Passed  
**Текущая позиция:** Sprint 5 закрыт, Sprint 6 — следующий.  
**Итого:** 14 спринтов · ~250–320ч · ~3–4 месяца соло-разработки (или ~1.5–2 месяца в плотном режиме).

---

## 📊 Сводная таблица всех 14 спринтов

| Спринт | Тема | Оценка | Статус | Целевые метрики |
|---|---|---|---|---|
| **1** | Bootstrap: JavaFX, WebView, basic chat | — | ✅ Closed | — |
| **2** | LLM integration (LangChain4j + Ollama) | — | ✅ Closed | — |
| **3** | Settings, themes, model switching | — | ✅ Closed | — |
| **3.5** | Streaming cancel research | — | ✅ Closed | F3 → бэклог |
| **4** | Export (.md, .json, .html, .pdf) + Search | — | ✅ Closed | 350 тестов · 42.9% |
| **5** | Tech debt: тесты, race fix, hygiene | — | ✅ Closed | 374 теста · 76.5% |
| **6** | Refactoring + P0-фиксы + тестовые дыры | 34–48ч | 🟡 NEXT | ~410 · 80% |
| **7** | God-классы до ~150 строк + хрупкие места | 25–39ч | ⚪ Planned | `ChatView` ~150 |
| **8** | Model Manager + SQLite infrastructure | 18–26ч | ⚪ Planned | Persist history |
| **9** | RAG + Multi-chat + Dual-LLM | 24–34ч | ⚪ Planned | RAG работает |
| **10** | Polish: presets, multi-line, tokens, i18n | 20–30ч | ⚪ Planned | Medium закрыт |
| **11** | Audio: Whisper, TTS, push-to-talk | 18–26ч | ⚪ Backlog | Voice работает |
| **12** | MCP + Tools + Vision + Thinking | 30–40ч | ⚪ Backlog | MCP работает |
| **13** | Agent mode + Function calling | 20–28ч | ⚪ Backlog | Agent работает |
| **14** | Long-term: release workflow, TestFX, docs | 15–25ч | ⚪ Backlog | v1.0 тег |

---

## 🟢 Sprint 1 — Bootstrap (Closed)

**Цель:** JavaFX + WebView каркас, отображение чата.

- Инициализация Maven-проекта (`pom.xml`, `module-info.java`).
- JavaFX Scene + WebView + `ChatViewBuilder`.
- `ChatSession` с in-memory историей (`HistoryEditor`).
- `ChatDispatcher` + `ChatListener`.
- `chat.html` + `chat.js` + `chat.css`.
- `AiChatApp` + `Launcher`.

---

## 🟢 Sprint 2 — LLM integration (Closed)

**Цель:** подключение к Ollama, streaming ответов.

- `LlmService` + `OllamaLlmService`.
- `StreamingCallback` + `LlmResponse`.
- `askStreaming` + `onToken` / `onComplete` / `onError`.
- `ErrorMessages.humanize`.
- `ChatSession.send` + `cancelCurrentRequest`.
- Markdown рендеринг через CommonMark.

---

## 🟢 Sprint 3 — Settings, themes, models (Closed)

- `AppConfig` + `AppDefaults` + `UserConfig`.
- `AppSettings` + `SettingsDialog`.
- 4 темы (Nord / Primer × light / dark).
- `switchModel` + `listModels` + `isAvailable`.
- `application.properties`.

---

## 🟢 Sprint 3.5 — Streaming cancel research (Closed)

- `Future.cancel(true)` в `ChatSession`.
- `cancelNote` в истории.
- `onRequestCancelled`.
- F3 → бэклог (HTTP не закрывается).

---

## 🟢 Sprint 4 — Export / Search (Closed)

- `ChatExporter` — `.md`, `.json`, `.html`, `.pdf`.
- `ChatSearchService` + `highlightMatches` + `scrollToMatch`.
- FileChooser с 4 фильтрами.
- `ChatScripts` typed wrapper.
- Search UI в `ChatViewBuilder`.

**Метрики:** coverage 41.3% → 42.9%, 350 тестов.

---

## 🟢 Sprint 5 — Tech debt (Closed)

- `OllamaLlmServiceTest` (PR #11, #10) — через `StubHttpServer` на `ServerSocket`.
- `UrlParser` унификация (PR #13, #12).
- `askStreaming` тесты + factory inject (PR #15, #14).
- Fix flaky `SwitchServer.happy` (PR #17, #16).
- Fix prompt refresh (PR #19, #18).
- Fix race в `submitStreamingRequest` (PR #55).
- Drop `requires jdk.httpserver` (#34).

**Метрики:** coverage 69.9% → 76.5%, 350 → 374 тестов.

---

## 🟡 Sprint 6 — Refactoring + P0 (NEXT)

**Цель:** P0-фиксы, разгрузка God-классов, тестовые дыры.  
**Оценка:** ~34–48ч.

### 🔴 High

| # | Задача | Оценка |
|---|---|---|
| 6.1 | Тест `Future.cancel(true)` → закрывает HTTP? (5.1a) | 2–3ч |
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
| 6.11 | Dirty-flag в `HistoryEditor` | 1–2ч |
| 6.12 | Кэш лямбд в `ChatDispatcher` | 1ч |
| 6.13 | `OllamaPingTest` через `StubHttpServer` | 2–3ч |
| 6.14 | `AppDefaultsTest` | 2–3ч |
| 6.15 | `UserConfigTest.splitCsv` + corrupted + concurrent | 2–3ч |
| 6.16 | `ChatScriptsTest` через mock `WebEngine` | 2–3ч |
| 6.17 | `AssetLoaderTest` | 1–2ч |
| 6.18 | `ChatExporter` edge cases | 1ч |
| 6.19 | `pom.xml` — явный `jackson-databind` | 0.5ч |
| 6.20 | `chat.html` → `lang="en"` | 0.5ч |
| 6.21 | `README` markdown | 0.5ч |

---

## ⚪ Sprint 7 — God-классы + хрупкие места

**Цель:** `ChatView` ~300 → ~150, `AppConfig` ~150 → ~100.  
**Оценка:** ~25–39ч.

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
| 7.8 | `RequestBuilder` public API + boundary | 2–3ч |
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
| 7.17 | `jdk.jsobject` deprecation | 1–2ч |
| 7.18 | Sonar QG thresholds tuning | 1–2ч |
| 7.19 | Release workflow на тег `v*` | 3–4ч |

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

## ⚪ Sprint 9 — RAG + Multi-chat + Dual-LLM

**Цель:** RAG, несколько чатов, сравнение моделей.  
**Оценка:** ~24–34ч (если соло — разбить на 2 спринта).

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 9.1 | F21: SQLite persist истории | 8–12ч | 🔴 High |
| 9.2 | F22: SQLite замена `UserConfig` | 6–8ч | 🟡 Medium |
| 9.3 | F23: SQLite FTS5 поиск | 6–8ч | 🟡 Medium |
| 9.4 | F24: UI список прошлых чатов | 6–8ч | 🟡 Medium |
| 9.5 | F25: Multi-chat | 8–12ч | 🟡 Medium |
| 9.6 | F26: Dual-LLM | 10–14ч | 🟡 Medium |

> Примечание: RAG (F27–F29) вынесен в Sprint 10, потому что это самая крупная фича, и её лучше делать после SQLite-persist.

---

## ⚪ Sprint 10 — RAG + Polish

**Цель:** RAG-индексация + Medium/Low из Wiki.  
**Оценка:** ~34–50ч (разбить на 2).

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 10.1 | F27: RAG индексация | 10–14ч | 🔴 High |
| 10.2 | F28: RAG эмбеддинги (nomic-embed-text) | 8–12ч | 🔴 High |
| 10.3 | F29: RAG UI (add / remove / reindex) | 6–8ч | 🟡 Medium |
| 10.4 | F1: Presets для system prompt | 2–3ч | 🟡 Medium |
| 10.5 | F3: Multi-line input | 3–4ч | 🟢 Low |
| 10.6 | F4: Token counting | 4–6ч | 🟢 Low |
| 10.7 | F5: Copy as Markdown / JSON | 1–2ч | 🟢 Low |
| 10.8 | F6: Auto-scroll toggle | 2–3ч | 🟢 Low |
| 10.9 | F7: i18n (ru/en) | 4–6ч | 🟢 Low |
| 10.10 | F8: Advanced search | 4–6ч | 🟢 Low |
| 10.11 | F9: Bookmarks / pinned | 3–4ч | 🟢 Low |
| 10.12 | F10: Branching диалога | 8–12ч | 🟡 Medium |
| 10.13 | F11: Hotkeys customization | 3–4ч | 🟢 Low |

---

## ⚪ Sprint 11 — Audio

**Цель:** голосовой ввод и озвучка.  
**Оценка:** ~18–26ч.

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 11.1 | F30: Whisper STT | 8–12ч | 🟡 Medium |
| 11.2 | F31: TTS озвучка | 6–8ч | 🟢 Low |
| 11.3 | F32: Push-to-talk | 4–6ч | 🟢 Low |

---

## ⚪ Sprint 12 — MCP + Tools + Vision + Thinking

**Цель:** расширения для LLM.  
**Оценка:** ~45–64ч (разбить на 2–3).

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 12.1 | F33: Function calling / tools | 8–12ч | 🟡 Medium |
| 12.2 | F34: MCP-серверы | 10–14ч | 🟡 Medium |
| 12.3 | F35: MCP UI | 4–6ч | 🟡 Medium |
| 12.4 | F36: MCP resources — локальные файлы | 6–8ч | 🟡 Medium |
| 12.5 | F37: MCP prompts | 3–4ч | 🟢 Low |
| 12.6 | F38: Vision (llava, gemma) | 6–8ч | 🟡 Medium |
| 12.7 | F39: Thinking mode (deepseek-r1, qwen3) | 4–6ч | 🟡 Medium |
| 12.8 | F40: Structured output / JSON mode | 4–6ч | 🟡 Medium |

---

## ⚪ Sprint 13 — Agent mode + Function calling

**Цель:** автономное выполнение задач.  
**Оценка:** ~20–28ч.

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 13.1 | F43: Agent mode | 12–16ч | 🟢 Low |
| 13.2 | F41: Multi-modal prompts | 6–8ч | 🟢 Low |
| 13.3 | F42: Tool-use history | 3–4ч | 🟢 Low |

---

## ⚪ Sprint 14 — Long-term

**Цель:** долгосрочные задачи, релиз.  
**Оценка:** ~15–25ч.

| # | Задача | Оценка |
|---|---|---|
| 14.1 | Release workflow на тег `v*` | 3–4ч |
| 14.2 | `README` / `SECURITY.md` | 2–3ч |
| 14.3 | TestFX для UI-тестов | 8–12ч |
| 14.4 | `jdk.jsobject` deprecation fix | 1–2ч |
| 14.5 | Sonar QG thresholds tuning | 1–2ч |

---

## 📊 Целевые метрики по спринтам

| Метрика | Sprint 5 | Sprint 6 | Sprint 7 | Sprint 8 | Sprint 9 | Sprint 10 | Sprint 14 |
|---|---|---|---|---|---|---|---|
| Тестов | 374 | ~410 | ~430 | ~450 | ~480 | ~500 | ~550 |
| Coverage | 76.5% | 80%+ | 82%+ | 84%+ | 85%+ | 85%+ | 87%+ |
| Duplications | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% |
| QG | Passed | Passed | Passed | Passed | Passed | Passed | Passed |
| Security | A | A | A | A | A | A | A |
| LOC | 3.8k | ~3.6k | ~3.4k | ~3.8k | ~4.4k | ~4.8k | ~5.0k |
| `ChatView` | ~500 | ~300 | ~150 | ~150 | ~150 | ~150 | ~150 |
| `AppConfig` | ~450 | ~150 | ~100 | ~100 | ~100 | ~100 | ~100 |

---

## 🎯 Ключевые вехи

| Веха | После спринта | Что достигнуто |
|---|---|---|
| **MVP+** | Sprint 8 | P0 закрыты, God-классы разгружены, Model Manager + SQLite |
| **Medium** | Sprint 10 | RAG, Multi-chat, Dual-LLM, i18n, presets |
| **Full** | Sprint 14 | Audio, MCP, Vision, Thinking, Agent mode, TestFX, v1.0 |

---

## 📌 Что не планируется (без изменений)

- Облачные LLM (OpenAI, Anthropic).
- Мобильная версия.
- Веб-версия.
- Многопользовательский режим.

---

## 📌 Итог

> **Full-сценарий: 14 спринтов, ~250–320ч.**  
> **MVP+: 6–8 спринтов, ~77–113ч.**  
> **Medium: 6–10 спринтов, ~130–170ч.**  
> **Full: 6–14 спринтов, ~250–320ч.**

Если хочешь — могу расписать **календарный план** (например, по 2 недели на спринт, с конкретными датами и milestone'ами в GitHub).