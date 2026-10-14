## Roadmap

Путь проекта: от Sprint 4 (фичи) через Sprint 5 (tech debt) к Sprint 6 (рефакторинг).

---

## 🟢 Sprint 4 — Export / search

> ✅ **CLOSED** — 100%, 1 closed

**Цель:** реализовать экспорт чата и поиск по истории.

**Что сделано:**
- Экспорт в 4 формата: `.md`, `.json`, `.html`, `.pdf`
- Поиск по истории с подсветкой и prev/next навигацией
- `FileChooser` с 4 фильтрами, формат по расширению

**Метрики на выходе:**
- Coverage: 41.3% → 42.9%
- Тестов: 350

**Ссылки:** PR #7, Issue #6

---

## 🟢 Sprint 5 — Tech debt

> ✅ **CLOSED** — 100%, 5 closed

**Цель:** укрепить фундамент — тесты на непокрытые ядра, рефакторинг дублирования, fix flaky.

**Что сделано:**

| # | Задача | PR | Issue | Status |
|---|---|---|---|---|
| 5.1 | OllamaLlmServiceTest via HttpServer | #11 | #10 | ✅ |
| 5.11 | UrlParser унификация | #13 | #12 | ✅ |
| — | askStreaming тесты + factory inject | #15 | #14 | ✅ |
| — | Fix flaky SwitchServer.happy | #17 | #16 | ✅ |
| — | Fix prompt refresh (switch + edit) | #19 | #18 | ✅ |

**Метрики на выходе:**
- Coverage: 69.9% → **76.5%** (+6.6 п.п.)
- Тестов: 350 → **374** (+24)
- Duplications: 0.5% → **0.0%**

---

## 🟡 Sprint 6 — Refactoring

> 🟡 **NEXT** — not started

**Цель:** вынести CRUD servers и prompts из AppConfig, оптимизировать UI-рендеринг, закрыть дыры в тестах.

**Baseline:** 374 теста, Coverage 76.5%, 0 issues, 0 duplications.

### 🔧 Фаза 1 — Рефакторинг

Крупные God-классы (AppConfig, ChatView) разбиваются на отдельные регистры и контроллеры.

| # | Задача | Оценка | Status |
|---|---|---|---|
| 6.1 | ServersRegistry — CRUD servers из AppConfig | 3-4 ч | 🟡 Next |
| 6.2 | PromptsRegistry — CRUD prompts из AppConfig | 3-4 ч | ⚪ Todo |
| 6.3 | ChatSearchController — search из ChatView | 3-4 ч | ⚪ Todo |
| 6.4 | ChatExportController — export из ChatView | 2-3 ч | ⚪ Todo |

**Итого:** 11-15 часов.

### ⚡ Фаза 2 — Оптимизация UI

| # | Задача | Оценка | Status |
|---|---|---|---|
| 6.5 | HTML кэш в TranscriptJson по messageId | 3-4 ч | ⚪ Todo |
| 6.6 | Dirty-flag snapshot в HistoryEditor | 1-2 ч | ⚪ Todo |
| 6.7 | Кэш лямбд в ChatDispatcher | 1 ч | ⚪ Todo |
| 6.8 | Batch save в UserConfig (debounce 500ms) | 2-3 ч | ⚪ Todo |

**Итого:** 7-10 часов.

### 🧪 Фаза 3 — Тесты

| # | Задача | Оценка | Status |
|---|---|---|---|
| 6.9 | OllamaPingTest через HttpServer | 2-3 ч | ⚪ Todo |
| 6.10 | AppDefaultsTest + UserConfigTest.splitCsv | 2-3 ч | ⚪ Todo |
| 6.11 | ChatScriptsTest через mock WebEngine | 2-3 ч | ⚪ Todo |
| 6.12 | ChatExporter edge cases | 1 ч | ⚪ Todo |
| 6.13 | AssetLoaderTest | 1-2 ч | ⚪ Todo |

**Итого:** 8-12 часов.

### 📊 Сводка

| Фаза | Оценка |
|---|---|
| 🔧 Рефакторинг | 11-15 ч |
| ⚡ Оптимизация | 7-10 ч |
| 🧪 Тесты | 8-12 ч |
| **Всего** | **26-37 часов** |

### 🗓 Порядок работы

| Сессия | Задача | Оценка |
|---|---|---|
| 1 | **6.1** ServersRegistry | 3-4 ч |
| 2 | **6.2** PromptsRegistry | 3-4 ч |
| 3 | **6.5** HTML кэш | 3-4 ч |
| 4 | **6.3** ChatSearchController | 3-4 ч |
| 5 | **6.9-6.13** — быстрые тесты | 8-12 ч |
| 6+ | Остатки: **6.4**, **6.6**, **6.7**, **6.8** | 6-8 ч |

---

## ✅ Definition of Done

Для каждой задачи Sprint 6:

- Issue создан и привязан к milestone
- Ветка создана от свежего master
- Код написан и покрыт тестами
- `mvn clean verify` локально зелёный
- PR создан с `Closes #NN`
- CI на PR зелёный
- Sonar QG Passed на PR
- Squash and merge
- Ветка удалена
- CI на master зелёный

---

## 📦 Бэклог (вне Sprint 6)

### 🔧 Технический долг

| # | Задача | Приоритет |
|---|---|---|
| 1.2 | `jdk.jsobject` deprecation warning в `module-info.java` | 🔴 High |
| 1.3 | Sonar Quality Gate thresholds tuning | 🟡 Medium |

### ✨ Фичи

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| F1 | Persist chat history между сессиями | 6-8 ч | 🔴 High |
| F2 | Presets для system prompt | 2-3 ч | 🟡 Medium |
| F3 | Streaming cancel через HTTP close langchain4j | 2-4 ч | 🟡 Medium |
| F4 | Multi-line input в TextArea | 3-4 ч | 🟢 Low |
| F5 | Token counting / cost | 4-6 ч | 🟢 Low |
| F6 | Экспорт в clipboard | 1-2 ч | 🟢 Low |
| F7 | Auto-scroll toggle | 2-3 ч | 🟢 Low |

### 🏗 Долгосрочное

| Задача | Оценка |
|---|---|
| Release workflow на тэг | 3-4 ч |
| README / SECURITY.md | 2-3 ч |
| TestFX для UI-тестов | 8-12 ч |