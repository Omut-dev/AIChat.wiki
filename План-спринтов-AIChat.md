## План спринтов AIChat

## Sprint 4 — Export / search (CLOSED)

Milestone: Sprint 4 — Export / search. 100%, 1 closed.

Что сделано:
- Экспорт чата в 4 формата: md, json, html, pdf
- Поиск по истории с подсветкой и навигацией
- FileChooser с 4 фильтрами, формат по расширению

Метрики на выходе: Coverage 41.3% → 42.9%, 350 тестов.

## Sprint 5 — Tech debt (CLOSED)

Milestone: Sprint 5 — Tech debt. 100%, 5 closed.

Что сделано:
- 5.1 OllamaLlmServiceTest via HttpServer — PR #11, issue #10
- 5.11 UrlParser унификация — PR #13, issue #12
- follow-up askStreaming тесты + factory inject — PR #15, issue #14
- fix flaky SwitchServer.happy — PR #17, issue #16
- fix prompt refresh (switch + edit) — PR #19, issue #18

Метрики на выходе: Coverage 69.9% → 76.5%, 374 теста, Duplications 0.5% → 0.0%.

## Sprint 6 — Refactoring (NEXT)

Цель: вынести CRUD servers и prompts из AppConfig, оптимизировать UI-рендеринг, закрыть дыры в тестах.

Baseline: 374 теста, Coverage 76.5%, 0 issues, 0 duplications.

### Фаза 1 — Рефакторинг

- 6.1 ServersRegistry — вынести CRUD servers из AppConfig. 3-4 часа.
- 6.2 PromptsRegistry — вынести CRUD prompts из AppConfig. 3-4 часа.
- 6.3 ChatSearchController — вынести search из ChatView. 3-4 часа.
- 6.4 ChatExportController — вынести export из ChatView. 2-3 часа.

Итого Фаза 1: 11-15 часов.

### Фаза 2 — Оптимизация UI

- 6.5 HTML кэш в TranscriptJson по messageId. 3-4 часа.
- 6.6 dirty-flag snapshot в HistoryEditor. 1-2 часа.
- 6.7 Кэш лямбд в ChatDispatcher. 1 час.
- 6.8 Batch save в UserConfig. 2-3 часа.

Итого Фаза 2: 7-10 часов.

### Фаза 3 — Тесты

- 6.9 OllamaPingTest через HttpServer. 2-3 часа.
- 6.10 AppDefaultsTest + UserConfigTest.splitCsv. 2-3 часа.
- 6.11 ChatScriptsTest через mock WebEngine. 2-3 часа.
- 6.12 ChatExporter edge cases. 1 час.
- 6.13 AssetLoaderTest. 1-2 часа.

Итого Фаза 3: 8-12 часов.

### Сводка Sprint 6

- Рефакторинг: 11-15 часов
- Оптимизация: 7-10 часов
- Тесты: 8-12 часов
- Всего: 26-37 часов

### Порядок работы

- Сессия 1: 6.1 ServersRegistry
- Сессия 2: 6.2 PromptsRegistry
- Сессия 3: 6.5 HTML кэш
- Сессия 4: 6.3 ChatSearchController
- Сессия 5: 6.9-6.13 (быстрые тесты)
- Сессия 6+: остатки (6.4, 6.6, 6.7, 6.8)

## Definition of Done

Для каждой задачи:
- Issue создан и привязан к milestone
- Ветка создана от свежего master
- Код написан и покрыт тестами
- mvn clean verify локально зелёный
- PR создан с Closes #NN
- CI на PR зелёный
- Sonar QG Passed на PR
- Squash and merge
- Ветка удалена
- CI на master зелёный

## Бэклог (вне Sprint 6)

Технический долг:
- 1.2 jdk.jsobject deprecation warning в module-info.java
- 1.3 Sonar Quality Gate thresholds tuning

Будущие фичи:
- F1 Persist chat history между сессиями (6-8 часов)
- F2 Presets для system prompt (2-3 часа)
- F3 Streaming cancel через HTTP close langchain4j (2-4 часа)
- F4 Multi-line input в TextArea (3-4 часа)
- F5 Token counting / cost (4-6 часов)
- F6 Экспорт в clipboard (1-2 часа)
- F7 Auto-scroll toggle (2-3 часа)

Долгосрочное:
- Release workflow на тэг
- README и SECURITY.md
- TestFX для UI-тестов