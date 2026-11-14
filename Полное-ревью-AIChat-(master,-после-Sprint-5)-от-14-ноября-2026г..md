# 📋 Полное ревью AIChat (master, после Sprint 5)

**Дата:** 2026-11-14  
**Ветка:** `master` (после мержа PR #55 — фикс флаки `SwitchServer.happy` и race в `submitStreamingRequest`)  
**Baseline метрики:** 374 теста · coverage 76.5% · duplications 0.0% · Sonar QG Passed · security A  
**Итоговая оценка кода:** **8.2 / 10**

---

## Резюме

Проект **AIChat** — настольное offline-приложение для работы с локальными LLM.  
Архитектура чёткая, слои разделены, интерфейсы узкие, DI через конструктор, отказоустойчивость конфига на высоком уровне.

**Сильные стороны:**

- Чёткое разделение слоёв: `chat/`, `config/`, `service/`, `ui/`, `utils/`
- Узкие интерфейсы: `ChatCommands`, `LlmService`, `StreamingCallback`
- Отказоустойчивый конфиг: миграция, self-heal, fallback
- Безопасность: Jsoup whitelist, XSS-защита, offline-by-design
- CI/CD: Sonar, JaCoCo, branch protection, Dependabot

**Слабые стороны:**

- `ChatView` ~500 строк — God-class
- `AppConfig` ~450 строк — 4 ответственности
- `OllamaLlmService` — 0% покрытия
- `ChatExporter.exportPdf` — resource leak при исключении
- HTTP-соединение не закрывается при `Future.cancel(true)`
- Нет теста на валидность PDF

---

## Оценка по критериям

| Критерий | Оценка | Комментарий |
|---|---|---|
| Архитектура | 8/10 | Чёткие слои, узкие интерфейсы, DI через конструктор |
| Читаемость | 9/10 | Отличные javadoc, единый стиль, осмысленные имена |
| SOLID | 7.5/10 | SRP местами нарушен, остальное — ок |
| DRY | 8/10 | Дублирование `parsePort` / `host` / `buildUrl` |
| KISS | 7/10 | `stripMarkdown` regex, `OllamaPing.countOccurrences` |
| YAGNI | 9/10 | Нет мёртвого кода, интерфейсы оправданы |
| Тестируемость | 8/10 | `chat/` — отлично, `service/` — 0%, UI — 0% |
| Потокобезопасность | 7.5/10 | `HistoryEditor` / `Dispatcher` ок; `ChatSession` — см. P0 |
| Обработка ошибок | 8.5/10 | `ErrorMessages`, self-heal, fallback |
| Производительность | 7/10 | Streaming render, HTML без кэша, save на каждое поле |
| Безопасность | 9/10 | Jsoup whitelist, XSS, offline |
| CI/CD | 9/10 | Sonar, JaCoCo, branch protection, Dependabot |

**Итого: 8.2/10**

---

## SOLID

### SRP — частично нарушен

**`AppConfig` (~450 строк)** — 4 ответственности:

1. Facade над `AppDefaults` + `UserConfig`
2. CRUD named servers
3. CRUD named prompts
4. Резолвинг настроек + self-heal + миграция

Разбить на:

- `ServersRegistry` (5.14)
- `PromptsRegistry` (5.15)
- `AppConfig` — facade над реестрами + резолвинг

**`ChatView` (~500 строк)** — 7+ ответственностей:

1. UI-события (send, attach, save, search, settings, theme)
2. Поиск (`searchTotalMatches`, `updateSearchControls`)
3. Экспорт (`onSave`, `export`, `defaultFileName`)
4. Hotkeys (`installAccelerators`)
5. JS bridge + scripts
6. Темы (`applyTheme`, `currentTheme`)
7. Статус/доступность (`onStatusChanged`, `hostLabel`)

Разбить на:

- `ChatSearchController` (5.12)
- `ChatExportController` (5.13)
- `ChatToolbarController`, `ChatInputController`, `ChatStatusController` (Sprint 6+)

**`OllamaLlmService`** — смешивает 3 ответственности:

1. LangChain4j streaming (`askStreaming`, `toLangchainMessage`)
2. HTTP ping (`isAvailable`, `listModels`, `openTagsConnection`)
3. Model management (`switchModel`, `rebuildModel`)

Разбить на:

- `OllamaHttpClient` (6.11) — `isAvailable`, `listModels`, `ping`
- `OllamaLlmService` — только streaming

### OCP — хорошо

`LlmService` — интерфейс, `OllamaLlmService` — реализация. Замена провайдера — без правок в `ChatSession`.

### LSP — ок

Единственная иерархия — `LlmService` / `OllamaLlmService`. Контракт соблюдён.

### ISP — хорошо

- `ChatCommands` (2 метода) — для JS bridge
- `StreamingCallback` (3 метода) — для LLM
- `ChatListener` (13 методов) — атомарные события

### DIP — хорошо

- `ChatSession` → `LlmService` (абстракция)
- `ChatView` → `ChatSession`
- `AiChatApp` — composition root

---

## DRY / KISS / YAGNI

### DRY — есть дублирование

| Дублирование | Где | Что делать |
|---|---|---|
| `parsePort` | `ServerEditDialog.parsePort` + `UrlParser.Parsed` (port range) | Вынести в `UrlParser.parsePort` (5.11) |
| `host` | `ChatView.hostLabel` + `UrlParser.host` + `OllamaPing` | Унифицировать в `UrlParser.host` |
| `buildServerUrl` | `AppConfig.buildServerUrl` + `UrlParser.Parsed.toUrl` | Переиспользовать `Parsed.toUrl` |
| Blank-check | `ChatSession.send`, `switchModel`, `switchServer`, `switchPrompt`, `attachFile` | Вынести helper `requireNonBlank` |
| CSS-класс notice | `ChatView.onNotice` (switch) + `showInfo` / `showSuccess` / `showError` | Вынести `NoticeLevel → cssClass` в enum |

### KISS — местами переусложнено

**`MarkdownRenderer.stripMarkdown`** — 10 regex-цепочек:

```kotlin
.replaceAll("(?<!\\*)\\*(?!\\*)(.+?)(?<!\\*)\\*(?!\\*)", "$1")
```

Хрупко:

- `*a* *b*` — greedy/backtracking может схлопнуть
- `_italic_` внутри `__bold__` — каша
- `**bold**` внутри `*italic **b** italic*` — не разберёт

Решение (7.4): CommonMark AST → обход и сбор текста. ~40 строк вместо 10 regex.

**`OllamaPing.countOccurrences`** — парсинг JSON через подстроку:

```kotlin
int count = countOccurrences(text, "\"name\"");
```

Если `"name": "foo\"name\"bar"` — посчитает неверно. Jackson был бы честнее и не медленнее.

**`ChatSession.requestRebuild`** — `synchronized` + `AtomicBoolean`.  
Синхронизации достаточно; `AtomicBoolean` избыточен (race между `requestRebuild` и `applyDeferredRebuild` не решается `AtomicBoolean` — оба под `this`).

### YAGNI — хорошо

- Нет мёртвого кода
- `ChatCommands`, `LlmService`, `StreamingCallback` — все используются
- `HistoryEditor`, `RequestHistoryBuilder` — оправданы

---

## Чистый код

### Что сделано правильно

- **Javadoc** — на всех публичных классах и методах, объясняет *почему*, а не *что*
- **Именование** — осмысленные имена (`AlarmHistoryWriter`, `RequestHistoryBuilder`, `ErrorMessages`)
- **Размер методов** — большинство ≤ 30 строк
- **`HistoryEditor`** — образец: `synchronized`, `snapshot()` возвращает `List.copyOf`
- **`ChatDispatcher.dispatch`** — ловит `Exception` на каждом слушателе, изоляция падений
- **`chat.js`** — идемпотентные декораторы (`dataset.decorated === 'yes'`)
- **`AppDefaults`** — fallback на hardcoded константы при отсутствии ресурса
- **`AppConfig.migrateLegacy*`** — миграция со старых ключей
- **`ErrorMessages.humanize`** — параметризованный маппинг исключений

### Что улучшить

- **`ChatView`** — God-class, см. SRP
- **`AppConfig`** — God-class, см. SRP
- **`MarkdownRenderer.stripMarkdown`** — regex-хрупкость
- **`ChatSession`** — `AtomicBoolean pendingRebuild` избыточен
- **`UrlParser.host`** — возвращает `url` как fallback (контринтуитивно)
- **`TranscriptJson.toJson`** — `lastUserId == null` работает случайно
- **`AssetLoader`** — кэш без эвикции (комментарий или Caffeine)
- **`OllamaLlmService.openTagsConnection`** — нет `Accept: application/json`
- **`ChatJsBridge.deleteMessage`** — нет проверки `messageId` на blank
- **`module-info.java`** — `jdk.httpserver` в main (нужен только тестам)
- **`pom.xml`** — `jackson-databind` только в `dependencyManagement`
- **`README.md`** — markdown-разметка в «Downloading models» съехала
- **`chat.html`** — `<html lang="ru">`, но UI английский

---

## Критичные дефекты (P0)

### 🔴 P0.1 — Гонка в `ChatSession.submitStreamingRequest`

**Код:**

```kotlin
Future<?> future = chatWorker.submit(() -> { ... });
currentRequest.set(future);   // ← ПОСЛЕ submit
```

**Сценарий:**

1. Поток A: `send()` → `requestToken = token` → `submitStreamingRequest` → `chatWorker.submit(...)`
2. Поток B: `cancelCurrentRequest()` → `requestToken.compareAndSet(token, null)` → `currentRequest.getAndSet(null)` возвращает `null` (ещё не установлен) → `request.cancel` не вызывается
3. Поток A: `currentRequest.set(future)` — future висит, никто не отменит. Соединение LangChain4j работает до таймаута

**Фикс:**

```kotlin
FutureTask<?> task = new FutureTask<>(() -> { ... });
currentRequest.set(task);
chatWorker.execute(task);
```

**Оценка:** 1-2 ч + regression-тест.

### 🔴 P0.2 — `askStreaming` не реагирует на `Future.cancel(true)`

`streamingModel.chat(messages, handler)` в LangChain4j — асинхронный. `latch.await(...)` блокирует поток. `Future.cancel(true)` прерывает поток, `onError` вызывается, но HTTP-запрос LangChain4j уже летит и читается во внутреннем пуле. `onToken` продолжает вызываться, `requestToken` не совпадает — чанки игнорируются, но соединение не закрывается.

**Направление:** если LangChain4j даёт `Closeable` — использовать. Иначе — ручной HTTP-клиент (`/api/chat` с `stream: true`) + `InputStream.close()`.

**Оценка:** 4-6 ч.

### 🔴 P0.3 — `ChatExporter.exportPdf` — утечка при исключении

```kotlin
PdfWriter.getInstance(doc, Files.newOutputStream(file));
doc.open();
// ...
finally { doc.close(); }
```

Если исключение до `doc.open()` — `OutputStream` не закрыт.

**Фикс:**

```kotlin
try (OutputStream out = Files.newOutputStream(file)) {
    PdfWriter.getInstance(doc, out);
    doc.open();
    // ...
} finally {
    doc.close();
}
```

**Оценка:** 2-3 ч + тест на валидность PDF.

---

## Важные дефекты (P1)

### 🟡 P1.1 — `UserConfig.save()` на каждое поле

`addServer` делает 5 `setServerField` → 5 записей файла. `setPromptField` — 2. `setTemperature` — 1. Плюс `Files.move` без `ATOMIC_MOVE`.

**Фикс:** debounce 500ms (6.2) + `ATOMIC_MOVE` с fallback.

### 🟡 P1.2 — `ChatView.busy` / `llmAvailable` — non-volatile

Формально ок (все мутации на FX-потоке через `Platform.runLater`), но при добавлении прямого доступа — race. Добавить `volatile` + комментарий про инвариант.

### 🟡 P1.3 — `UrlParser.host` возвращает URL как fallback

```kotlin
return host != null ? host : url;   // ← контринтуитивно
```

`ChatView.hostLabel()` даст `"Local, http://127.0.0.1:11434"` — странный лейбл.

**Фикс:** вернуть `null`, fallback — у вызывающего (7.5).

### 🟡 P1.4 — `TranscriptJson.toJson` — неявный контракт

```kotlin
node.put("editable", message.id().equals(lastUserId));
```

Если `lastUserId = null`, `String.equals(null) = false` — работает случайно.

**Фикс:**

```kotlin
boolean editable = lastUserId != null && message.id().equals(lastUserId);
```

### 🟡 P1.5 — `AssetLoader` — кэш без эвикции

`HashMap` растёт бесконечно. Задокументировать «кэш на процесс» или взять Caffeine.

---

## Мелкие замечания (P2)

| # | Место | Замечание |
|---|---|---|
| P2.1 | `OllamaLlmService.openTagsConnection` | Нет `Accept: application/json` |
| P2.2 | `ChatJsBridge.deleteMessage` | Нет проверки `messageId` на blank |
| P2.3 | `ChatScripts.highlightMatches` | `instanceof Number` — правильно |
| P2.4 | `module-info.java` | `jdk.httpserver` в main (нужен только тестам) |
| P2.5 | `pom.xml` | `jackson-databind` только в `dependencyManagement` |
| P2.6 | `README.md` | Markdown-разметка в «Downloading models» |
| P2.7 | `chat.html` | `<html lang="ru">`, но UI английский |
| P2.8 | `application.properties` | System prompt на русском, остальное на английском |
| P2.9 | `ChatSession.requestRebuild` | `AtomicBoolean` избыточен |
| P2.10 | `ChatExporter.exportPdf` | Не проверяется валидность PDF в тестах |

---

## Состояние тестов

### Что отлично

| Класс | Покрытие | Комментарий |
|---|---|---|
| `ChatSessionTest` | ~95% | Real threading, latches, все ветки |
| `HistoryEditorTest` | ~95% | Concurrency smoke, все операции |
| `ChatDispatcherTest` | ~95% | Concurrency, failure isolation |
| `AppConfigTest` | ~90% | Миграция, self-heal, 100 серверов |
| `ChatExporterTest` | ~90% | 30 тестов, все 4 формата |
| `MarkdownRendererTest` | ~90% | Sanitize, strip, XSS |
| `ErrorMessagesTest` | ~90% | Parameterized, wrapped, self-reference |
| `RequestHistoryBuilderTest` | ~90% | Edge cases |
| `ChatSearchServiceTest` | ~90% | 14 тестов |
| `AppSettingsTest` | ~90% | Boundary |
| `UrlParserTest` | ~90% | Boundary |

### Критичные дыры

| # | Тест | Приоритет | Оценка |
|---|---|---|---|
| **T0** | Race-тест `submitStreamingRequest` (P0.1) | 🔴 High | 1-2ч |
| **T1** | `OllamaLlmServiceTest` через JDK `HttpServer` | 🔴 High | 4-6ч |
| **T1a** | Тест: `Future.cancel(true)` закрывает HTTP? (P0.2) | 🔴 High | 2-3ч |
| **T-PDF** | `exportPdf` — открыть PDF, извлечь текст | 🔴 High | 2-3ч |
| T4 | `AppDefaultsTest` | 🟡 Medium | 1-2ч |
| T5 | `UserConfigTest.splitCsv` + concurrent save | 🟡 Medium | 1-2ч |
| T8 | `AssetLoaderTest` | 🟡 Medium | 1-2ч |
| T9 | `ChatScriptsTest` через mock `WebEngine` | 🟡 Medium | 2-3ч |
| T6 | Диалоги — рефакторинг `parsePort` в `UrlParser` + тесты | 🟡 Medium | 2-3ч |

**Ключевая дыра, не отмеченная в старом плане:** нет теста на валидность PDF. Файл создаётся, но не проверяется, что он читается и содержит текст.

---

## Актуализация Sprint 5

Sprint 5 в новой редакции **частично выполнен** — PR #55 смерджен в мастер. Задачи `5.0` (fix race в `submitStreamingRequest`) — **закрыта**. Осталось:

### Итоговый Sprint 5 (актуальная редакция)

| # | Задача | Оценка | Приоритет | Зависимости | Статус |
|---|---|---|---|---|---|
| **5.1** | `OllamaLlmServiceTest` через JDK `HttpServer` | 4-6ч | 🔴 High | — | ⚪ Todo |
| **5.1a** | Тест: `Future.cancel(true)` закрывает HTTP? | 2-3ч | 🔴 High | 5.1 | ⚪ Todo |
| **T-PDF** | Тест на валидность PDF (в рамках 6.1) | 2-3ч | 🔴 High | — | ⚪ Todo |
| **5.11** | `UrlParser` + перенос `parsePort` из `ServerEditDialog` | 3-4ч | 🟡 Medium | — | ⚪ Todo |
| **5.14** | `ServersRegistry` — вынести CRUD серверов | 3-4ч | 🟡 Medium | 5.11 | ⚪ Todo |
| **5.15** | `PromptsRegistry` — вынести CRUD промптов | 3-4ч | 🟡 Medium | 5.11 | ⚪ Todo |
| **5.7** | HTML-кэш в `TranscriptJson` по `messageId` | 2-3ч | 🟡 Medium | — | ⚪ Todo |
| **5.12** | `ChatSearchController` — вынести поиск | 3-4ч | 🟡 Medium | 5.14/5.15 | ⚪ Todo |
| **5.13** | `ChatExportController` — вынести экспорт | 2-3ч | 🟡 Medium | 5.14/5.15 | ⚪ Todo |
| **5.8** | Dirty-flag snapshot в `HistoryEditor` | 1-2ч | 🟢 Low | — | ⚪ Todo |
| **5.9** | Кэш лямбд в `ChatDispatcher` | 1ч | 🟢 Low | — | ⚪ Todo |

**Итого: ~28-42ч** (с учётом T-PDF и потенциальной F3).

### Порядок работы (строгий)

```text
5.1 → 5.1a → T-PDF → 5.11 → 5.14 → 5.15 → 5.7 → 5.12 → 5.13 → 5.8 → 5.9
```

**Не перескакивать:**

- Не начинать 5.14/5.15 до 5.1a
- Не начинать 5.12/5.13 до 5.14/5.15
- Не начинать F20 (SQLite) до закрытия Sprint 5

---

## Актуализация Sprint 6

### Из старого плана осталось

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| **6.1** | `ChatExporter.exportPdf` → try-with-resources + тест PDF | 2-3ч | 🔴 High |
| **6.2** | `UserConfig.save` — atomic move + debounce 500ms | 3-4ч | 🟡 Medium |
| **6.3** | F3 (если не закрыт в 5.1a) — streaming cancel через HTTP close | 4-6ч | 🔴 High |
| **6.4** | `ChatScriptsTest` через mock `WebEngine` | 2-3ч | 🟡 Medium |
| **6.5** | `AssetLoaderTest` — `wrapInHtml`, кэш | 1-2ч | 🟡 Medium |
| **6.6** | `AppDefaultsTest` — bundled, fallback, invalid | 2-3ч | 🟡 Medium |
| **6.7** | `UserConfigTest.splitCsv` + corrupted + concurrent | 2-3ч | 🟡 Medium |
| **6.8** | `ChatExporter` edge cases: `escapeHtml`, `roleHeader` | 1ч | 🟢 Low |
| **6.9** | `OllamaPingTest` через `HttpServer` | 2-3ч | 🟡 Medium |

**Итого: ~19-28ч.**

### Что переехало в Sprint 5

- 6.1 / 6.2 / 6.5 / 6.6 / 6.7 (частично) → Sprint 5
- 6.3 (ServersRegistry) → 5.14
- 6.4 (PromptsRegistry) → 5.15
- 6.5 (HTML-кэш) → 5.7
- 6.6 (dirty-flag) → 5.8
- 6.7 (кэш лямбд) → 5.9

### Sprint 6+ (новые пункты)

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| **6.10** | `ChatView` декомпозиция: `Toolbar` / `Input` / `Status` / `Theme` / `Hotkey` контроллеры | 8-12ч | 🟡 Medium |
| **6.11** | `OllamaHttpClient` — вынести `isAvailable` / `listModels` / `ping` | 4-6ч | 🟡 Medium |
| **6.12** | `RequestBuilder` — `RequestHistoryBuilder` → public API + boundary | 2-3ч | 🟢 Low |
| **6.13** | `stripMarkdown` через CommonMark AST | 4-6ч | 🟢 Low |
| **6.14** | `UrlParser.host` → `null` + `ChatView.hostLabel` | 1-2ч | 🟢 Low |
| **6.15** | `pom.xml`: явный `jackson-databind` | 0.5ч | 🟢 Low |
| **6.16** | `module-info.java`: убрать `jdk.httpserver` из main | 0.5ч | 🟢 Low |
| **6.17** | `README.md`: markdown в «Downloading models» | 0.5ч | 🟢 Low |
| **6.18** | `chat.html`: `<html lang="en">` | 0.5ч | 🟢 Low |

**Итого Sprint 6+: ~22-35ч.**

---

## Новый Sprint 7

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| **7.1** | `AppConfig` декомпозиция: `ServersRegistry`, `PromptsRegistry`, `SettingsResolver` | 6-8ч | 🟡 Medium |
| **7.2** | `ChatView` → `ChatPresenter` / `ChatViewController` (MVC) | 8-12ч | 🟡 Medium |
| **7.3** | `UserConfig` → `PropertiesStore` + `UserConfig` (typed facade) | 3-4ч | 🟢 Low |
| **7.4** | `stripMarkdown` через CommonMark AST | 4-6ч | 🟢 Low |
| **7.5** | `ChatSession` — `submitStreamingRequest` через `CompletableFuture` | 2-3ч | 🟡 Medium |
| **7.6** | F12 / F13 (Model Manager) | 10-14ч | 🔴 High |
| **7.7** | F20 (SQLite инфраструктура) | 4-6ч | 🔴 High |

**Итого: ~37-53ч.**

---

## Итоговые рекомендации

### Начать прямо сейчас — 5.1 (`OllamaLlmServiceTest`)

Причины:

1. Самая большая дыра (0% на сервисном классе)
2. Разблокирует 5.1a (проверка cancel)
3. Разблокирует F3 (если утечка подтвердится)
4. Тесты — страховка для рефакторингов

### Не перескакивать

- Не начинать 5.14 / 5.15 до 5.1a
- Не начинать 5.12 / 5.13 до 5.14 / 5.15
- Не начинать F20 (SQLite) до закрытия Sprint 5

### Целевые метрики

| Метрика | После Sprint 5 | Цель после Sprint 6 | Цель после Sprint 7 |
|---|---|---|---|
| Тестов | 374 | ~410 | ~450 |
| Coverage | 76.5% | 80%+ | 82%+ |
| Duplications | 0.0% | 0.0% | 0.0% |
| Open issues (Sonar) | 0 | 0 | 0 |
| Quality Gate | Passed | Passed | Passed |
| Security rating | A | A | A |
| Lines of Code | 3.8k | ~3.6k | ~3.4k |
| Largest class | `ChatView` ~500 | `ChatView` ~300 | `ChatView` ~150 |
| `AppConfig` | ~450 | ~150 | ~100 |

### Что стоит добавить в план

- **T0** — race-тест `submitStreamingRequest` (1-2ч)
- **T-PDF** — тест PDF (2-3ч)
- **F3** — эскалация до High, если 5.1a покажет утечку
- **6.10** — `ChatView` декомпозиция — Sprint 6+
- **6.11** — `OllamaHttpClient` — Sprint 6+

### Что не делать

- Не трогать `stripMarkdown` regex до Sprint 6+ — работает, но хрупко; property-based тесты (T11 / T12) — преждевременно
- Не делать `TestFX` — тяжело, хрупко, лучше рефакторить валидаторы в testable utils
- Не начинать SQLite / RAG / Model Manager до закрытия Sprint 6

---

**Итоговая оценка кода: 8.2/10.** Для пет-проекта — очень хорошо.

До 9+ не хватает:

- декомпозиции `ChatView` / `AppConfig`
- покрытия `service/`
- устранения P0-дефектов (`submitStreamingRequest`, HTTP-cancel, `exportPdf`)

План Sprint 5 после корректировки: **~30-42ч** (с учётом T-PDF и потенциальной F3), с приоритетом на стабильность и критические тесты.