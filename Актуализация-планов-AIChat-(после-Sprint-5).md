# Актуализация планов AIChat (после Sprint 5)

## Что изменилось

Ревью выявило два критичных дефекта, которые до сих пор не были в планах:

1. **Гонка в `ChatSession.submitStreamingRequest`** — `currentRequest.set(future)` выполняется после `executor.submit`, из-за чего Stop, нажатый в узком окне, не отменяет future. Соединение висит до таймаута.
2. **Cancel не закрывает HTTP-соединение langchain4j** — это был F3 (Medium), но по факту это утечка ресурсов на каждое нажатие Stop. Поднимаем до High.

Плюс две структурные проблемы:
- `ChatView` — God-class (~500 строк), растёт.
- `AppConfig` — ~450 строк, раздувается двумя коллекциями (servers, prompts).

И две тестовые дыры:
- `OllamaLlmService` — 0% покрытия.
- `ChatExporter.exportPdf` — не проверяется, что PDF валиден.

## Sprint 5 — новая редакция

**Было:** 5.1 → 5.11 → 5.7 → 5.14 → 5.15 → 5.12 → остальное по мере появления времени.

**Стало — 10 пунктов в строгом порядке:**

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 5.0 | Фикс гонки в `submitStreamingRequest` + regression-тест | 1-2ч | 🔴 High |
| 5.1 | `OllamaLlmServiceTest` через JDK `HttpServer` | 4-6ч | 🔴 High |
| 5.1a | Тест: `Future.cancel(true)` закрывает ли HTTP? Если нет — эскалация F3 | 2-3ч | 🔴 High |
| 5.11 | `UrlParser` + перенос `parsePort` из `ServerEditDialog` | 3-4ч | 🟡 Medium |
| 5.14 | `ServersRegistry` — вынести CRUD серверов из `AppConfig` | 3-4ч | 🟡 Medium |
| 5.15 | `PromptsRegistry` — вынести CRUD промптов из `AppConfig` | 3-4ч | 🟡 Medium |
| 5.7 | HTML-кэш в `TranscriptJson` по `messageId` | 2-3ч | 🟡 Medium |
| 5.12 / 5.13 | `ChatSearchController` + `ChatExportController` | 4-6ч | 🟡 Medium |
| 5.8 | Dirty-flag snapshot в `HistoryEditor` | 1-2ч | 🟢 Low |
| 5.9 | Кэш лямбд в `ChatDispatcher` | 1ч | 🟢 Low |

**Итого:** ~24-33ч. По сравнению с прошлой редакцией (28-38ч) — короче, но с более критичным порядком: сначала стабильность, потом рефакторинг, потом оптимизация.

### Зависимости

- **5.0 → 5.1a** — оба про отмену, логично делать подряд. Если 5.1a покажет, что HTTP не закрывается, 5.0 и F3 сливаются в одну задачу.
- **5.11 → 5.14/5.15** — `UrlParser` разблокирует упрощение `AppConfig`.
- **5.14/5.15 → 5.12/5.13** — сначала стабилизировать конфиг, потом резать `ChatView`. Иначе два рефакторинга пересекутся.
- **5.7** можно делать в любой момент после 5.1a.

## Sprint 6 — новая редакция

Из прошлого плана 6.1/6.2/6.5/6.6/6.7 переехали в Sprint 5. Осталось:

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 6.1 | `ChatExporter.exportPdf` → try-with-resources + тест на валидность PDF | 2-3ч | 🔴 High |
| 6.2 | `UserConfig.save` — atomic move + batch save (debounce 500ms) | 3-4ч | 🟡 Medium |
| 6.3 | `F3` (если не закрыт в 5.1a) — streaming cancel через HTTP close | 4-6ч | 🔴 High |
| 6.4 | `ChatScriptsTest` через mock `WebEngine` | 2-3ч | 🟡 Medium |
| 6.5 | `AssetLoaderTest` — wrapInHtml, кэш | 1-2ч | 🟡 Medium |
| 6.6 | `AppDefaultsTest` — bundled, fallback, invalid values | 2-3ч | 🟡 Medium |
| 6.7 | `UserConfigTest.splitCsv` + corrupted file + concurrent save | 2-3ч | 🟡 Medium |
| 6.8 | `ChatExporter` edge cases: `escapeHtml` (все спецсимволы), `roleHeader` | 1ч | 🟢 Low |
| 6.9 | `OllamaPingTest` через `HttpServer` | 2-3ч | 🟡 Medium |

**Итого:** ~19-28ч.

## Sprint 7 — новый

Не было в предыдущих планах, но нужно. Это структурные вещи, без которых проект упрётся в потолок.

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 7.1 | `ChatView` декомпозиция: `ChatToolbarController`, `ChatInputController`, `ChatStatusController` | 8-12ч | 🟡 Medium |
| 7.2 | `OllamaHttpClient` — вынести `isAvailable` / `listModels` / `ping` из `OllamaLlmService` | 4-6ч | 🟡 Medium |
| 7.3 | `RequestBuilder` — `RequestHistoryBuilder` → public API + boundary-тесты (max=1, max=2, system-only) | 2-3ч | 🟢 Low |
| 7.4 | `stripMarkdown` через CommonMark AST → plain text вместо regex | 4-6ч | 🟢 Low |
| 7.5 | `UrlParser.host` — вернуть `null` вместо url-fallback + обновить `ChatView.hostLabel` | 1-2ч | 🟢 Low |
| 7.6 | `pom.xml`: явный `jackson-databind` в `<dependencies>` | 0.5ч | 🟢 Low |
| 7.7 | `module-info.java`: убрать `jdk.httpserver` из main (нужен только тестам) | 0.5ч | 🟢 Low |
| 7.8 | README: починить markdown-разметку в блоке «Downloading models» | 0.5ч | 🟢 Low |

**Итого:** ~21-33ч.

## Что осталось из прежних планов (без изменений)

**Фичи (после Sprint 7, по приоритету):**

- 🔴 High: F20 (SQLite инфраструктура), F21 (persist истории), F27 (RAG индексация), F28 (RAG эмбеддинги), F12/F13 (Model Manager).
- 🟡 Medium: F1 (Presets для system prompt), F2 (Streaming cancel — уже частично в 5.1a/6.3), F3–F6 (multiline input, token counting, copy, auto-scroll), F14 (load/unload моделей), F19 (model presets), F22–F24 (SQLite config/search/UI), F25–F26 (multi-chat, dual-LLM), F29 (RAG UI), F30 (Whisper), F33–F42 (tools, MCP, vision, thinking, JSON mode).
- 🟢 Low: F7 (i18n), F8 (advanced search), F9 (bookmarks), F11 (hotkeys), F15 (prompt library), F17–F18 (Modelfile export, aliases), F31–F32 (TTS, push-to-talk), F37 (MCP prompts), F41–F43 (multi-modal, tool-use history, agent mode).

**Долгосрочное:**

- Release workflow на тэг (`v*`).
- README / SECURITY.md.
- TestFX для UI-тестов.
- JavaFX `jdk.jsobject` deprecation fix.
- Sonar Quality Gate thresholds tuning.

**Не планируется (без изменений):** облачные LLM, мобильная версия, веб-версия, многопользовательский режим.

## Метрики — цель после Sprint 7

| Метрика | После Sprint 5 | Цель после Sprint 7 |
|---|---|---|
| Тестов | 374 | ~430 |
| Coverage | 76.5% | 80%+ |
| Duplications | 0.0% | 0.0% |
| Open issues (Sonar) | 0 | 0 |
| Quality Gate | Passed | Passed |
| Security rating | A | A |
| Lines of Code | 3.8k | ~3.6k (после декомпозиции) |
| Крупнейший класс | `ChatView` ~500 строк | ~150 строк |
| `AppConfig` | ~450 строк | ~150 строк |

## Итоговая рекомендация

**Начать прямо сейчас с 5.0.** Это 1-2 часа, и это единственный дефект в ревью, который реально воспроизводится под нагрузкой и приводит к утечке соединения. После него — 5.1 (тесты сервиса), потом 5.1a (проверка cancel).

Дальше по порядку из таблицы Sprint 5. Не перескакивать на рефакторинг (5.14/5.15) до 5.0 — иначе будете рефакторить код с известным багом.