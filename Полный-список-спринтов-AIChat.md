# 🗓 Полный список спринтов AIChat

**Дата плана:** 2026-11-14  
**Baseline:** 374 теста · coverage 76.5% · 0 issues · Sonar QG Passed  
**Текущая позиция:** Sprint 5 закрыт, Sprint 6 — следующий.

---

## 📊 Сводная таблица

| Спринт | Тема | Оценка | Статус |
|---|---|---|---|
| **Sprint 1** | Bootstrap: JavaFX, WebView, basic chat | — | ✅ Closed |
| **Sprint 2** | LLM integration (LangChain4j + Ollama) | — | ✅ Closed |
| **Sprint 3** | Settings, themes, model switching | — | ✅ Closed |
| **Sprint 3.5** | Streaming cancel research | — | ✅ Closed |
| **Sprint 4** | Export (.md, .json, .html, .pdf) + Search | — | ✅ Closed |
| **Sprint 5** | Tech debt: тесты, race fix, module-info hygiene | — | ✅ Closed |
| **Sprint 6** | Refactoring + P0-фиксы + тестовые дыры | ~34–48ч | 🟡 NEXT |
| **Sprint 7** | God-классы до ~150 строк + хрупкие места | ~25–39ч | ⚪ Planned |
| **Sprint 8** | Model Manager + SQLite infrastructure | ~18–26ч | ⚪ Planned |
| **Sprint 9** | RAG + Multi-chat + Dual-LLM | ~24–34ч | ⚪ Planned |
| **Sprint 10** | Polish: presets, multi-line, tokens, i18n | ~20–30ч | ⚪ Planned |
| **Sprint 11** | Audio: Whisper, TTS, push-to-talk | ~18–26ч | ⚪ Backlog |
| **Sprint 12** | MCP + Tools + Vision + Thinking | ~30–40ч | ⚪ Backlog |
| **Sprint 13** | Agent mode + Function calling | ~20–28ч | ⚪ Backlog |
| **Sprint 14** | Long-term: release workflow, TestFX, docs | ~15–25ч | ⚪ Backlog |

**Итого до MVP+ (6–8):** ~77–113ч.  
**Итого до Medium (6–10):** ~130–170ч.  
**Итого до Full (6–14):** ~250–320ч.

---

## 🟢 Sprint 1 — Bootstrap

**Статус:** ✅ Closed  
**Цель:** JavaFX + WebView каркас, отображение чата.

**Задачи:**
- Инициализация Maven-проекта (`pom.xml`, `module-info.java`).
- JavaFX Scene + WebView + `ChatViewBuilder`.
- `ChatSession` с in-memory историей (`HistoryEditor`).
- `ChatDispatcher` + `ChatListener`.
- `chat.html` + `chat.js` + `chat.css` базовые.
- `AiChatApp` + `Launcher`.

---

## 🟢 Sprint 2 — LLM integration

**Статус:** ✅ Closed  
**Цель:** подключение к Ollama через LangChain4j, streaming ответов.

**Задачи:**
- `LlmService` + `OllamaLlmService`.
- `StreamingCallback` + `LlmResponse`.
- `askStreaming` + `onToken` / `onComplete` / `onError`.
- `ErrorMessages.humanize`.
- `ChatSession.send` + `cancelCurrentRequest`.
- Markdown рендеринг через CommonMark.

---

## 🟢 Sprint 3 — Settings, themes, models

**Статус:** ✅ Closed  
**Цель:** настройки, темы, переключение моделей.

**Задачи:**
- `AppConfig` + `AppDefaults` + `UserConfig`.
- `AppSettings` + `SettingsDialog`.
- 4 темы (Nord / Primer × light / dark).
- `switchModel` + `listModels` + `isAvailable`.
- `application.properties`.

---

## 🟢 Sprint 3.5 — Streaming cancel research

**Статус:** ✅ Closed  
**Цель:** исследование отмены streaming.

**Задачи:**
- `Future.cancel(true)` в `ChatSession`.
- `cancelNote` в истории.
- `onRequestCancelled` событие.
- Задокументировано: HTTP-соединение LangChain4j **не** закрывается → F3 в бэклог.

---

## 🟢 Sprint 4 — Export / Search

**Статус:** ✅ Closed  
**Цель:** экспорт и поиск.

**Задачи:**
- `ChatExporter` — `.md`, `.json`, `.html`, `.pdf`.
- `ChatSearchService` + `highlightMatches` + `scrollToMatch`.
- FileChooser с 4 фильтрами.
- `ChatScripts` typed wrapper.
- Search UI в `ChatViewBuilder`.

**Метрики:** coverage 41.3% → 42.9%, 350 тестов.  
**PR:** #7, #6.

---

## 🟢 Sprint 5 — Tech debt

**Статус:** ✅ Closed  
**Цель:** укрепить фундамент.

**Задачи:**
- `OllamaLlmServiceTest` (PR #11, #10) — через `StubHttpServer` на `ServerSocket` (не `jdk.httpserver`).
- `UrlParser` унификация (PR #13, #12).
- `askStreaming` тесты + factory inject (PR #15, #14).
- Fix flaky `SwitchServer.happy` (PR #17, #16).
- Fix prompt refresh (PR #19, #18).
- Fix race в `submitStreamingRequest` (PR #55).
- Drop `requires jdk.httpserver` (#34).
- `OllamaLlmService` package-private factory constructor.

**Метрики:** coverage 69.9% → 76.5% (+6.6 п.п.), 350 → 374 тестов.

---

## 🟡 Sprint 6 — Refactoring + P0

**Статус:** 🟡 NEXT  
**Цель:** P0-фиксы, разгрузка God-классов, тестовые дыры.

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
| 6.18 | `ChatExporter` edge cases (`escapeHtml`, `roleHeader`) | 1ч |
| 6.19 | `pom.xml` — явный `jackson-databind` | 0.5ч |
| 6.20 | `chat.html` → `<html lang="en">` | 0.5ч |
| 6.21 | `README` markdown в «Downloading models» | 0.5ч |

**Итого:** ~34–48ч.

---

## ⚪ Sprint 7 — God-классы + хрупкие места

**Статус:** ⚪ Planned  
**Цель:** `ChatView` ~300 → ~150, `AppConfig` ~150 → ~100, убрать хрупкие regex.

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
| 7.10 | `TranscriptJson.toJson` — явный null-check | 0.5ч |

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
| 7.19 | Release workflow на тег `v*` | 3–4ч |

**Итого:** ~25–39ч.

---

## ⚪ Sprint 8 — Model Manager + SQLite infrastructure

**Статус:** ⚪ Planned  
**Цель:** управление моделями (F12/F13) и инфраструктура SQLite (F20).

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 8.1 | F12: список доступных моделей (`/api/tags`) в UI | 4–6ч | 🔴 High |
| 8.2 | F13: pull / delete / show info | 6–8ч | 🔴 High |
| 8.3 | F14: load / unload / keep_alive | 4–6ч | 🟡 Medium |
| 8.4 | F20: SQLite infrastructure + миграции схемы | 4–6ч | 🔴 High |

**Итого:** ~18–26ч.

---

## ⚪ Sprint 9 — RAG + Multi-chat + Dual-LLM

**Статус:** ⚪ Planned  
**Цель:** RAG-индексация документов, несколько чатов, сравнение моделей.

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 9.1 | F27: RAG — индексация локальных документов | 10–14ч | 🔴 High |
| 9.2 | F28: RAG — эмбеддинги + векторный поиск (nomic-embed-text) | 8–12ч | 🔴 High |
| 9.3 | F29: RAG — UI для управления индексом | 6–8ч | 🟡 Medium |
| 9.4 | F25: Multi-chat | 8–12ч | 🟡 Medium |
| 9.5 | F26: Dual-LLM сравнение | 10–14ч | 🟡 Medium |

**Итого:** ~42–60ч. **Разбить на 2 спринта, если делается соло.**

---

## ⚪ Sprint 10 — Polish: presets, multi-line, tokens, i18n

**Статус:** ⚪ Planned  
**Цель:** добить Medium/Low из Wiki Features.

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 10.1 | F1: Presets для system prompt | 2–3ч | 🟡 Medium |
| 10.2 | F3: Multi-line input (TextArea) | 3–4ч | 🟢 Low |
| 10.3 | F4: Token counting / cost | 4–6ч | 🟢 Low |
| 10.4 | F5: Copy as Markdown / JSON | 1–2ч | 🟢 Low |
| 10.5 | F6: Auto-scroll toggle | 2–3ч | 🟢 Low |
| 10.6 | F7: i18n (ResourceBundle ru/en) | 4–6ч | 🟢 Low |
| 10.7 | F8: Advanced search (regex, whole word) | 4–6ч | 🟢 Low |
| 10.8 | F9: Bookmarks / pinned messages | 3–4ч | 🟢 Low |
| 10.9 | F10: Branching диалога | 8–12ч | 🟡 Medium |
| 10.10 | F11: Hotkeys customization | 3–4ч | 🟢 Low |

**Итого:** ~34–50ч. **Разбить на 2 спринта.**

---

## ⚪ Sprint 11 — Audio

**Статус:** ⚪ Backlog  
**Цель:** голосовой ввод и озвучка.

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 11.1 | F30: Whisper STT | 8–12ч | 🟡 Medium |
| 11.2 | F31: TTS озвучка | 6–8ч | 🟢 Low |
| 11.3 | F32: Push-to-talk | 4–6ч | 🟢 Low |

**Итого:** ~18–26ч.

---

## ⚪ Sprint 12 — MCP + Tools + Vision + Thinking

**Статус:** ⚪ Backlog  
**Цель:** расширения для LLM.

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 12.1 | F33: Function calling / tools | 8–12ч | 🟡 Medium |
| 12.2 | F34: MCP-серверы | 10–14ч | 🟡 Medium |
| 12.3 | F35: MCP UI (add / remove / enable) | 4–6ч | 🟡 Medium |
| 12.4 | F36: MCP resources — локальные файлы | 6–8ч | 🟡 Medium |
| 12.5 | F37: MCP prompts | 3–4ч | 🟢 Low |
| 12.6 | F38: Vision (llava, gemma) | 6–8ч | 🟡 Medium |
| 12.7 | F39: Thinking mode (deepseek-r1, qwen3) | 4–6ч | 🟡 Medium |
| 12.8 | F40: Structured output / JSON mode | 4–6ч | 🟡 Medium |

**Итого:** ~45–64ч. **Разбить на 2–3 спринта.**

---

## ⚪ Sprint 13 — Agent mode + Function calling

**Статус:** ⚪ Backlog  
**Цель:** автономное выполнение задач.

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 13.1 | F43: Agent mode | 12–16ч | 🟢 Low |
| 13.2 | F41: Multi-modal prompts | 6–8ч | 🟢 Low |
| 13.3 | F42: Tool-use history | 3–4ч | 🟢 Low |

**Итого:** ~21–28ч.

---

## ⚪ Sprint 14 — Long-term

**Статус:** ⚪ Backlog  
**Цель:** долгосрочные задачи.

| # | Задача | Оценка |
|---|---|---|
| 14.1 | Release workflow на тег `v*` | 3–4ч |
| 14.2 | `README` / `SECURITY.md` | 2–3ч |
| 14.3 | TestFX для UI-тестов | 8–12ч |
| 14.4 | `jdk.jsobject` deprecation fix | 1–2ч |
| 14.5 | Sonar QG thresholds tuning | 1–2ч |

**Итого:** ~15–23ч.

---

## 🎯 Три сценария

| Сценарий | Спринты | Оценка | Что получаем |
|---|---|---|---|
| 🟢 **MVP+** | 6–8 | ~77–113ч | P0-фиксы, God-классы, Model Manager, SQLite |
| 🟡 **Medium** | 6–10 | ~130–170ч | + RAG, Multi-chat, Dual-LLM, presets, i18n |
| 🔴 **Full** | 6–14 | ~250–320ч | + Audio, MCP, Vision, Thinking, Agent mode |

---

## 📌 Что не планируется

- Облачные LLM (OpenAI, Anthropic) — проект намеренно offline.
- Мобильная версия (Android / iOS).
- Веб-версия.
- Многопользовательский режим.

---

## 📌 Итог одной строкой

> **14 спринтов** — полный путь проекта.  
> **8 спринтов** — MVP+ (P0 + God-классы + Model Manager + SQLite).  
> **10 спринтов** — Medium (все High+Medium из Wiki Features).