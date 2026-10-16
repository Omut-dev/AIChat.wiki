# Полное ревью AIChat после Sprint 5

## 1. ОБЩАЯ ОЦЕНКА

**Оценка: 8.2/10** — крепкий, хорошо спроектированный проект уровня «пет-проект, который не стыдно показать».

| Критерий | Оценка | Комментарий |
|---|---|---|
| Архитектура | 9/10 | Чёткое разделение слоёв, узкие интерфейсы, DI через конструктор |
| Читаемость | 9/10 | Отличные javadoc, осмысленные имена, единый стиль |
| Тестируемость | 7/10 | Chat покрыт хорошо, UI — 0%, сервис — 0% (запланировано) |
| Потокобезопасность | 7.5/10 | История и dispatcher — ок; есть гонки в ChatSession и WebView |
| Обработка ошибок | 8/10 | ErrorMessages, self-heal, fallback'и — молодцы |
| Производительность | 7/10 | Есть боттлнеки (streaming render, HTML без кэша, save на каждое поле) |
| Безопасность | 9/10 | Jsoup whitelist, XSS-защита, offline-by-design |
| CI/CD | 9/10 | Sonar, JaCoCo, branch protection, Dependabot, secret scanning |

---

## 2. АРХИТЕКТУРА — что сделано правильно

### 2.1 Разделение слоёв
```
chat/    — домен: Session, HistoryEditor, Dispatcher, Exporter, Search
config/  — AppConfig (facade) + AppDefaults (bundled) + UserConfig (persisted)
service/ — LlmService (interface) + OllamaLlmService (impl)
ui/      — ChatView, ViewBuilder, Scripts, Bridge, Dialogs, AssetLoader
utils/   — UrlParser, TimeFormat, Throwables
```
Каждый слой знает только о том, что ниже. `chat` не зависит от `ui`. `service` не знает о JavaFX. Это правильно.

### 2.2 Узкие интерфейсы
- `ChatCommands` — мост видит только `deleteFrom` и `editUserMessage`, а не весь `ChatSession`.
- `LlmService` — тестируется через mock factory.
- `StreamingCallback` — три метода, ничего лишнего.
- `ChatListener` — 13 методов, но они атомарные и по одному событию.

### 2.3 Инкапсуляция истории
`HistoryEditor` — образцовый класс: `synchronized`, `snapshot()` возвращает `List.copyOf`, снаружи нельзя получить mutable reference. Отлично.

### 2.4 Изоляция падений
`ChatDispatcher.dispatch` ловит `Exception` на каждого слушателя — один упавший листенер не ломает остальных.

### 2.5 Отказоустойчивость конфига
- `AppDefaults` — если `application.properties` нет, работают hardcoded константы.
- `UserConfig.load` — если файл битый, стартуем с пустым.
- `AppConfig.migrateLegacy*` — миграция со старых ключей.
- `ensureLocalServer` / `ensureDefaultPrompt` — self-heal.

Это редкость в пет-проектах. Респект.

### 2.6 Идемпотентность JS-декораторов
`chat.js` использует `dataset.decorated` / `dataset.copyDecorated` — повторный вызов `renderTranscript` не плодит кнопки. Хорошо.

---

## 3. ПРОБЛЕМЫ — критичные и важные

### 🔴 P0. Гонка в `ChatSession.submitStreamingRequest`

```java
Future<?> future = executor.submit(() -> { ... });
currentRequest.set(future);   // ← устанавливается ПОСЛЕ submit
```

**Сценарий:**
1. Поток A вызывает `send()`, ставит `requestToken = token`, заходит в `submitStreamingRequest`.
2. `executor.submit(...)` возвращает `future`, но **ещё не успел** выполнить `currentRequest.set(future)`.
3. Пользователь жмёт Stop → `cancelCurrentRequest`: `requestToken` сбрасывается в null, `currentRequest.getAndSet(null)` возвращает **null** (потому что ещё не установлен).
4. Поток A доходит до `currentRequest.set(future)` — теперь там висит future, который никто не отменит.

Результат: HTTP-соединение langchain4j продолжает работать до таймаута, `onToken` игнорируется (токен уже null), но ресурсы тратятся.

**Фикс:** устанавливать `currentRequest` до `submit`:
```java
FutureTask<?> task = new FutureTask<>(() -> { ... });
currentRequest.set(task);
executor.execute(task);
```
Или использовать `CompletableFuture` с явной отменой.

---

### 🔴 P0. `OllamaLlmService.askStreaming` не реагирует на `Future.cancel(true)`

```java
streamingModel.chat(messages, handler);  // асинхронно
latch.await(timeoutMinutes, TimeUnit.MINUTES);  // блокирует поток
```

`Future.cancel(true)` прерывает поток, стоящий на `latch.await` → кидается `InterruptedException` → `callback.onError(e)`. **Но** langchain4j уже отправил HTTP-запрос и продолжает читать стрим в своём внутреннем пуле. `onToken` будет вызываться до конца ответа, только `requestToken` уже не совпадает — и все чанки игнорируются. Соединение не закрывается.

Это ровно F3 из плана. Правильно приоритизирован как Medium, но по факту это **утечка ресурсов на каждый cancel** — стоит поднять до High.

**Направление фикса:**
- Если langchain4j даёт `StreamingChatModel` с `close()`/`cancel()` — использовать.
- Иначе — перейти на ручной HTTP-клиент для streaming (Ollama `/api/chat` с `stream: true`), где можно закрыть `InputStream`.

---

### 🟡 P1. `ChatExporter.exportPdf` — потенциальная утечка потока

```java
PdfWriter.getInstance(doc, Files.newOutputStream(file));
doc.open();
...
finally {
    doc.close();  // закрывает ли DocumentOutputStream, но не исходный OutputStream
}
```

OpenPDF's `Document.close()` обычно закрывает writer, но не гарантированно при исключении до `doc.open()`. Надёжнее — try-with-resources на `OutputStream`.

---

### 🟡 P1. `ChatView` — God-class (уже ~500 строк)

Держит:
- Все UI-события (send, attach, save, search, settings, theme)
- Поиск (searchTotalMatches, searchCurrentIndex, updateSearchControls)
- Экспорт (onSave, export, defaultFileName)
- Хоткеи (installAccelerators)
- JS bridge + скрипты
- Темы
- Статус/доступность

План 5.12-5.15 (ChatSearchController, ChatExportController, ServersRegistry, PromptsRegistry) — правильный шаг, но недостаточный. Нужен ещё `ChatToolbarController` и `ChatInputController`.

---

### 🟡 P1. `MarkdownRenderer.stripMarkdown` — regex-хрупкость

```java
.replaceAll("(?<!\\*)\\*(?!\\*)(.+?)(?<!\\*)\\*(?!\\*)", "$1")
```

Это не сработает для `*a* *b*` (greedy/backtracking), и `_italic_` внутри `__bold__`. Плюс `**bold**` внутри `*italic **b** italic*` — каша.

Для «copy as plain text» это терпимо (пользователь поправит), но стоит добавить property-based тесты (T11/T12 из плана) — рандомные строки не должны кидать исключение и не должны оставлять незакрытые `**`.

---

### 🟡 P1. `UserConfig.save()` вызывается на КАЖДОЕ поле

`setServerField` → `save()`. `addServer` делает 5 вызовов → 5 записей файла. То же в `setPromptField`, `setTemperature` и т.д.

На медленном диске или при массовом CRUD — заметно. План 6.8 (batch save с debounce) — правильный.

**Побочно:** `Files.move(tmp, file, REPLACE_EXISTING)` без `ATOMIC_MOVE`. Не критично на Linux/macOS (rename атомарен), но на Windows может быть не атомарно. Добавить `StandardCopyOption.ATOMIC_MOVE` в try/catch с fallback.

---

### 🟡 P1. `ChatView.busy` и `llmAvailable` — non-volatile

Читаются/пишутся только на FX-потоке через `Platform.runLater` — формально ок. Но `updateControls()` вызывается из `onThinkingStarted`, `onThinkingFinished`, `onStatusChanged`, и в каждом `busy` уже установлен. Race возможен, если `Platform.runLater` из разных потоков перемешает порядок. Реально — маловероятно, но стоит хотя бы задокументировать инвариант «все мутации — на FX-потоке» или сделать `volatile`.

---

### 🟢 P2. `UrlParser.host` возвращает url как fallback

```java
public static String host(String url) {
    if (url == null || url.isBlank()) return url;
    try {
        String host = URI.create(url).getHost();
        return host != null ? host : url;
    } catch (IllegalArgumentException e) {
        return url;
    }
}
```

Это контринтуитивно: метод называется `host`, но может вернуть полный URL. Лучше возвращать `null` или пустую строку, а fallback делать у вызывающего. В `ChatView.hostLabel()` это приведёт к `"Local, http://127.0.0.1:11434"` — странный лейбл.

---

### 🟢 P2. `TranscriptJson.toJson` — `lastUserId` возвращает `null`

`node.put("editable", message.id().equals(null))` — `String.equals(null)` возвращает `false`, так что работает. Но контракт неявный. Лучше явно: `String lastUserId = ...; boolean editable = lastUserId != null && message.id().equals(lastUserId);`.

---

### 🟢 P2. `AssetLoader` — кэш без эвикции

`assetCache` и `templateCache` — `HashMap`, растут бесконечно. На практике ключей единицы, но если добавите пользовательские шаблоны — утечёт. Задокументировать «кэш на процесс» или взять `Caffeine`.

---

### 🟢 P2. `OllamaPing.ping` — парсинг JSON через `countOccurrences`

```java
int count = countOccurrences(text, "\"name\"");
```

Если в ответе есть строка `"name": "foo\"name\"bar"` — посчитает неверно. Для Test-кнопки сойдёт, но `ObjectMapper` был бы честнее и не медленнее.

---

## 4. ТЕСТЫ — состояние

Согласен с планом, но добавлю уточнений:

### Что уже отлично
- `ChatSessionTest` — real threading, latches, все ветки. Образец.
- `HistoryEditorTest` — concurrency smoke.
- `AppConfigTest` — миграция, self-heal, 100 серверов.

### Что критично добавить (с приоритетами выше плана)
| # | Тест | Приоритет | Оценка |
|---|---|---|---|
| **T1** | `OllamaLlmServiceTest` через `HttpServer` | 🔴 High | 4-6ч |
| **T1.5** | **Тест на race в `submitStreamingRequest`** (см. P0) | 🔴 High | 1-2ч |
| **T1.6** | **Тест на cancel через `Future.cancel(true)`** — проверить, что HTTP закрыт | 🔴 High | 2-3ч |
| T4 | `AppDefaultsTest` | 🟡 Medium | 1-2ч |
| T5 | `UserConfigTest.splitCsv` + concurrent save | 🟡 Medium | 1ч |
| T6 | Диалоги — рефакторинг `parsePort` в `UrlParser` + тесты | 🟡 Medium | 2ч |

### Что план недооценивает
- **T6** — TestFX тяжёлый и хрупкий. Рефакторинг валидаторов в testable util — верный путь, но там ещё `PromptEditDialog` (name non-blank) и `SettingsDialog` (spinner ranges). Это 3-4 класса валидации + тесты. Реальная оценка — **4-6ч**, не 2-3.
- **T11/T12** (property-based) — на текущей зрелости проекта преждевременно. Лучше потратить время на T1.5/T1.6.

### Ключевая дыра, не отмеченная в плане
**Нет тестов на `ChatExporter.exportPdf`** — файл создаётся, но не проверяется, что PDF валиден и содержит текст. Достаточно `PDFBox` или `OpenPDF` reader в тесте: открыть, извлечь текст, проверить наличие ролей.

---

## 5. АКТУАЛИЗАЦИЯ ПЛАНОВ

### Sprint 5 (текущий план) — корректировка порядка

**Было:** 5.1 → 5.11 → 5.7 → 5.14 → 5.15 → 5.12

**Рекомендую:**

1. **5.0 (новое)** — фикс гонки в `submitStreamingRequest` + тест. **1-2ч.** Критично для стабильности.
2. **5.1** — `OllamaLlmServiceTest` через `HttpServer`. **4-6ч.** Заодно проверить T1.6 (cancel закрывает HTTP?) — если нет, это F3 в активной разработке.
3. **5.11** — `UrlParser` + перенос `parsePort` из `ServerEditDialog`. **3-4ч.** Разблокирует 5.14/5.15 и T6.
4. **5.14 / 5.15** — `ServersRegistry` / `PromptsRegistry`. **6-8ч суммарно.** `AppConfig` сейчас ~450 строк — после рефакторинга ~150.
5. **5.7** — HTML кэш в `TranscriptJson`. **2-3ч.** Ощутимо на длинных чатах.
6. **5.12 / 5.13** — `ChatSearchController` / `ChatExportController`. **4-6ч.**
7. **5.8** — dirty-flag в `HistoryEditor`. **1-2ч.**
8. **5.9** — кэш лямбд в `ChatDispatcher`. **1ч.**

**Итого:** ~25-35ч вместо 28-38ч, но с более критичным порядком.

### Что стоит добавить в план (не было)

- **F0 (новое, High):** Починить `exportPdf` на try-with-resources и добавить тест.
- **F3 (из плана Medium → High):** Streaming cancel через HTTP close. Без него каждый Stop — утечка.
- **F4.5 (новое, Medium):** `UserConfig` atomic move + batch save — объединить с F6.8.
- **T1.5/T1.6 (новое, High):** race-тесты на cancel.
- **T-PDF (новое, Medium):** тест на PDF-экспорт.
- **F-strip (новое, Low):** `stripMarkdown` через нормальный парсер (CommonMark AST → текст) вместо regex.

### Sprint 6 (в плане) — согласен, но перемешать

- 6.1 / 6.2 (`ServersRegistry` / `PromptsRegistry`) — **перенести в Sprint 5** (см. выше).
- 6.3 / 6.4 (`ChatSearchController` / `ChatExportController`) — оставить.
- 6.5 (HTML кэш) — **перенести в Sprint 5**.
- 6.6 (dirty-flag) — **перенести в Sprint 5**.
- 6.7 (кэш лямбд) — **перенести в Sprint 5**.
- 6.8 (batch save) — оставить, но добавить atomic move.
- 6.9-6.13 — оставить, но 6.9 (OllamaPingTest) уже покрывается 5.1.

### Sprint 6+ (новые пункты)

- **F0.1:** `ChatView` декомпозиция (Toolbar, Input, Status, Theme, Hotkeys — отдельные контроллеры). **8-12ч.** Иначе God-class будет расти.
- **F0.2:** `HistoryEditor` → `RequestHistoryBuilder` переехать в `chat` package как `RequestBuilder` с тестами на boundary (max=1, max=2, system-only). Уже тестируется, но стоит явно.
- **F0.3:** `OllamaLlmService` — вынести HTTP-часть (`isAvailable`, `listModels`, `ping`) в `OllamaHttpClient`, чтобы тестировалось без langchain4j. **4-6ч.**

---

## 6. МЕЛОЧИ, КОТОРЫЕ СТОИТ ЗАМЕТИТЬ

1. **`module-info.java`** — `requires jdk.httpserver` в main; это только для тестов. В тестах `useModulePath=false` в surefire, так что не критично, но `jdk.httpserver` в runtime-модуле — лишнее.
2. **`pom.xml`** — `jackson-annotations` подключён явно, `jackson-databind` только в `dependencyManagement`. Явно добавьте `jackson-databind` в `<dependencies>`.
3. **`README.md`** — блок «Downloading models» съехал: заголовок отдельно, таблица отдельно, code fence в одном месте отсутствует. Пробежаться markdown-lint'ом.
4. **`chat.html`** — `<html lang="ru">`, а строки в UI английские. Либо i18n, либо `lang="en"`.
5. **`application.properties`** — system prompt на русском, остальное на английском. Согласованность отсутствует, но это не баг.
6. **`ChatJsBridge.editUserMessage`** — если `editDialog.apply` вернёт null, метод тихо выходит. Хорошо. Но `deleteMessage` не проверяет, что `messageId` не blank — полагается на `ChatSession.deleteFrom`. Двойная защита не помешает.
7. **`OllamaLlmService.openTagsConnection`** — не устанавливает `Accept: application/json`. Ollama не требует, но правильно.
8. **`ChatScripts.highlightMatches`** — `engine.executeScript` может вернуть `Integer` (Nashorn/GraalJS) или `Double` (некоторые движки). Проверка `instanceof Number` — правильно.

---

## 7. ИТОГ

**Что сделано отлично:**
- Архитектура, слои, интерфейсы.
- Тестирование chat-слоя (реально хорошо).
- Отказоустойчивость конфига (migration, self-heal).
- Безопасность (Jsoup, offline).
- CI/CD (Sonar, branch protection).

**Что критично поправить:**
1. **Гонка в `submitStreamingRequest`** — реальная, воспроизводимая под нагрузкой.
2. **Cancel не закрывает HTTP** — каждая отмена = утечка до таймаута.
3. **`exportPdf` — resource leak** при исключении.
4. **`OllamaLlmServiceTest`** — главный незакрытый тест.
5. **`ChatView` — God-class**, растёт.

**План Sprint 5** правильный по духу, но:
- Начать не с 5.1, а с **фикса P0-гонки + теста** (1-2ч).
- Перенести 5.14/5.15/5.7/5.8/5.9/5.12/5.13 из Sprint 6 в Sprint 5 (они готовы по зависимостям).
- Добавить F3 как High, а не Medium.
- Добавить T-PDF и T1.5/T1.6.

**Оценка после корректировки:** ~30-40ч на Sprint 5 (вместо 28-38), но с приоритетом на стабильность и критические тесты.

**Оценка качества кода: 8.2/10.** Для пет-проекта — очень хорошо. До 9+ не хватает: устранения гонок, покрытия service-слоя, декомпозиции ChatView.