# 🗓 Sprint 7 — План (обновлённый)

**Статус:** ⚪ Planned (начинается после закрытия Sprint 6)
**Baseline (после Sprint 6):** ~410 тестов · coverage 80%+ · 0 issues · 0 duplications · Sonar QG Passed
**Длительность:** ~25–39ч (Вариант A — refactor + polish)
**Цель:** закрыть оставшиеся P1/P2 из ревью, добить God-классы до ~150 строк, убрать хрупкие места. Крупные фичи (Model Manager, SQLite) перенесены в Sprint 8.

---

## 🎯 Приоритеты (High → Low)

### 🔴 High — сначала, структурные вещи

| # | Задача | Оценка | Причина |
|---|--------|--------|---------|
| 7.1 | ChatView → MVC: ChatPresenter / ChatViewController / ChatToolbarController / ChatInputController / ChatStatusController / ChatThemeController / ChatHotkeyController | 8–12ч | SRP: довести ChatView с ~300 до ~150 строк |
| 7.2 | OllamaHttpClient — вынести isAvailable / listModels / ping из OllamaLlmService | 4–6ч | SRP + ISP: OllamaLlmService — только streaming |
| 7.5 | AppConfig → SettingsResolver (после 6.5/6.6, добить до ~100 строк) | 3–4ч | SRP: AppConfig после Sprint 6 ~150 строк |
| 7.6 | submitStreamingRequest → CompletableFuture (вместо FutureTask + AtomicReference) | 2–3ч | P0.1: упростить управление cancel |

### 🟡 Medium — рефакторинг и оптимизация

| # | Задача | Оценка | Причина |
|---|--------|--------|---------|
| 7.7 | UserConfig → PropertiesStore (generic key-value) + UserConfig (typed facade) | 3–4ч | SRP + чистота: отделить persistence от типизации |
| 7.8 | RequestBuilder — RequestHistoryBuilder → public API + boundary-тесты (max=1, max=2, system-only) | 2–3ч | KISS + тестируемость |
| 7.9 | UrlParser.host → null (вместо url-fallback) + обновить ChatView.hostLabel | 1–2ч | P1.3: контринтуитивно |
| 7.10 | TranscriptJson.toJson — явная проверка lastUserId != null | 0.5ч | P1.4: неявный контракт |

### 🟢 Low — хрупкие места и мелочи

| # | Задача | Оценка | Причина |
|---|--------|--------|---------|
| 7.11 | stripMarkdown через CommonMark AST → plain text (вместо 10 regex) | 4–6ч | P1.6 / KISS |
| 7.12 | OllamaPing.countOccurrences → Jackson-парсинг | 1–2ч | P1.7 / KISS |
| 7.13 | ChatSession.requestRebuild — убрать AtomicBoolean (достаточно volatile boolean под synchronized(this)) | 0.5ч | P1.8 |
| 7.14 | AssetLoader — комментарий про «кэш на процесс» или Caffeine | 1–2ч | P1.5 |
| 7.15 | ChatJsBridge.deleteMessage — blank-check на messageId | 0.5ч | P2.2 |
| 7.16 | OllamaLlmService.openTagsConnection — Accept: application/json | 0.5ч | P2.1 |
| 7.17 | module-info.java — jdk.jsobject deprecation fix (или задокументировать) | 1–2ч | Долгосрочное из Wiki |
| 7.18 | Sonar QG thresholds tuning | 1–2ч | Долгосрочное из Wiki |
| 7.19 | Release workflow на тег v* (GitHub Actions) | 3–4ч | Долгосрочное из Wiki |

---

## 📅 Порядок работы (строгий)
