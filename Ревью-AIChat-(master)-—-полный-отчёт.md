# 📋 Ревью AIChat (master) — полный отчёт

**Дата:** 2026-11-14  
**Ветка:** `master` (после PR #55)  
**Метрики:** 374 теста · coverage 76.5% · duplications 0.0% · Sonar QG Passed  
**Итоговая оценка:** **8.2 / 10**

---

## 1. Что просмотрено

**`chat/`** (13): `AIChatMessage`, `ChatCommands`, `ChatDispatcher`, `ChatExporter`, `ChatListener`, `ChatSearchService`, `ChatSession`, `ErrorMessages`, `HistoryEditor`, `LlmResponse`, `NoticeLevel`, `RequestHistoryBuilder`, `StreamingCallback`.

**`config/`** (5): `AppConfig`, `AppDefaults`, `AppSettings`, `ConfigKeys`, `UserConfig`.

**`service/`** (2): `LlmService`, `OllamaLlmService`.

**`ui/`** (17): `AssetLoader`, `ChatDialogs`, `ChatJsBridge`, `ChatScripts`, `ChatView`, `ChatViewBuilder`, `EditMessageDialog`, `HtmlTemplate`, `MarkdownRenderer`, `OllamaPing`, `PromptEditDialog`, `PromptItem`, `ServerEditDialog`, `ServerItem`, `SettingsDialog`, `Theme`, `TranscriptJson`.

**`utils/`** (3): `Throwables`, `TimeFormat`, `UrlParser`.

**Тесты:** `ChatSessionTest` (+ nested), `OllamaLlmServiceTest` (+ `StubHttpServer`).

**Ресурсы и билд:** `application.properties`, `application.css`, `chat.css`, `chat.html`, `chat.js`, `highlight.min.js`, `github.min.css`, `github-dark.min.css`, `pom.xml`, `module-info.java`, `README.md`, `Launcher.java`, `AiChatApp.java`.

**Wiki:** Home, About, Features, Roadmap, Sprint 5–6 планы, Full Review, Актуализация планов.

---

## 2. Итоговая оценка

| Критерий | Оценка | Замечание |
|---|---|---|
| Архитектура | 8/10 | Слои разделены, но 2 God-класса |
| Читаемость | 9/10 | Javadoc на всех публичных методах |
| **SOLID** | **7.5/10** | SRP нарушен в `ChatView` / `AppConfig` / `OllamaLlmService` |
| **DRY** | **8/10** | Дубли `parsePort`, `host`, `buildServerUrl`, blank-check |
| **KISS** | **7/10** | `stripMarkdown` regex, `OllamaPing.countOccurrences` |
| **YAGNI** | **9/10** | Мёртвого кода нет, интерфейсы оправданы |
| Тестируемость | 8.5/10 | `chat/` и `service/` покрыты; UI — 0% |
| Потокобезопасность | 7.5/10 | См. P0.1 в `submitStreamingRequest` |
| Обработка ошибок | 8.5/10 | `ErrorMessages`, self-heal, fallback |
| Безопасность | 9/10 | Jsoup whitelist, offline |
| CI/CD | 9/10 | Sonar, JaCoCo, branch protection |

**Итого: 8.2 / 10.**

---

## 3. SOLID (по всем файлам)

### SRP — 🟡 нарушен в трёх местах

**`AppConfig` (~450 строк)** — 4 ответственности: facade + CRUD servers + CRUD prompts + резолвинг/self-heal.  
→ После `ServersRegistry` / `PromptsRegistry` сократится до ~150.

**`ChatView` (~500 строк)** — 7 ответственностей: UI-события + search + export + hotkeys + JS bridge + theme + status.  
→ После `ChatSearchController` / `ChatExportController` / `ChatToolbarController` / `ChatInputController` / `ChatStatusController` сократится до ~150.

**`OllamaLlmService`** — смешивает LangChain4j streaming + HTTP ping (`isAvailable`, `listModels`) + model management.  
→ HTTP-часть → `OllamaHttpClient`.

Остальные SRP-чистые: `ChatDispatcher`, `HistoryEditor`, `ChatExporter`, `ChatSearchService`, `AppDefaults`, `UserConfig`, `UrlParser`, `TimeFormat`, `Throwables`, `AssetLoader`, `ChatDialogs`, `ChatScripts`, `ChatJsBridge`, `HtmlTemplate`, `MarkdownRenderer`, `TranscriptJson`, `Theme`.

### OCP / LSP / ISP / DIP — ✅ ок

- **OCP:** `LlmService` интерфейс, `OllamaLlmService` реализация.
- **LSP:** единственная иерархия — `LlmService`, контракт соблюдён.
- **ISP:** `ChatCommands` (2 метода), `StreamingCallback` (3), `ChatListener` (13 атомарных).
- **DIP:** `ChatSession` → `LlmService`; `AiChatApp` — composition root.

---

## 4. DRY (по всем файлам)

| Дублирование | Где | Решение |
|---|---|---|
| `parsePort` | `ServerEditDialog.parsePort` + `UrlParser.Parsed` (порт 1..65535) | Вынести в `UrlParser.parsePort` (5.11) |
| `host` | `ChatView.hostLabel`, `UrlParser.host`, `OllamaPing` | Унифицировать в `UrlParser.host` |
| `buildServerUrl` | `AppConfig.buildServerUrl` + `UrlParser.Parsed.toUrl` | Использовать `Parsed.toUrl` |
| Blank-check | `ChatSession.send` / `switchModel` / `switchServer` / `switchPrompt` / `attachFile` | Helper `requireNonBlank` |
| `cssClass` для notice | `ChatView.onNotice` (switch) + `showInfo` / `showSuccess` / `showError` | `NoticeLevel.cssClass()` в enum |

---

## 5. KISS (по всем файлам)

**`MarkdownRenderer.stripMarkdown`** — 10 regex. `*a* *b*` схлопывает, `_italic_` внутри `__bold__` ломается.  
→ **7.4:** CommonMark AST → plain text (~40 строк).

**`OllamaPing.countOccurrences`** — считает `"name"` подстрокой. `"name": "foo\"name\"bar"` посчитает неверно. Jackson честнее.

**`ChatSession.requestRebuild`** — `synchronized` + `AtomicBoolean`. `AtomicBoolean` избыточен: оба метода под `this`.

---

## 6. YAGNI — ✅ ок

Мёртвого кода нет. `ChatCommands`, `LlmService`, `StreamingCallback`, `HistoryEditor`, `RequestHistoryBuilder` — все используются.

---

## 7. P0 — критичные

### P0.1 — race в `submitStreamingRequest`

```kotlin
Future<?> future = chatWorker.submit(() -> { ... });
currentRequest.set(future);   // ← после submit
```

Если `cancelCurrentRequest` успевает до `currentRequest.set(future)`, future не отменяется → HTTP-соединение висит до timeout.

**Проверить:** в присланном `ChatSessionTest` regression-теста на это окно **нет** — есть `cancel` (с блокировкой через latch), но он не покрывает «submit ещё не вернулся».

**Оценка:** 1-2ч + regression-тест.

### P0.2 — `Future.cancel(true)` не закрывает HTTP

`OllamaLlmServiceTest.askStreaming` мокает `StreamingChatModel.chat(...)` через `doAnswer` — тест **синхронный**, HTTP не задействован. Отмена HTTP **не покрыта**.

**Оценка:** 2-3ч на тест (5.1a) + 4-6ч на фикс (F3), если тест покажет утечку.

### P0.3 — `ChatExporter.exportPdf` — утечка

`Files.newOutputStream(file)` не в try-with-resources. При исключении до `doc.open()` — leak.

**Оценка:** 2-3ч + тест валидности PDF (T-PDF).

---

## 8. P1 — важные

- **P1.1** `UserConfig.save()` на каждое поле + `Files.move` без `ATOMIC_MOVE`.
- **P1.2** `ChatView.busy` / `llmAvailable` — non-volatile.
- **P1.3** `UrlParser.host` возвращает `url` как fallback → `ChatView.hostLabel` даёт `"Local, http://..."`.
- **P1.4** `TranscriptJson.toJson` — `String.equals(null)` работает случайно.
- **P1.5** `AssetLoader` — HashMap без эвикции.
- **P1.6** `MarkdownRenderer.stripMarkdown` — regex-хрупкость.
- **P1.7** `OllamaPing.countOccurrences` — парсинг JSON через подстроку.
- **P1.8** `ChatSession.requestRebuild` — `AtomicBoolean` избыточен.

---

## 9. P2 — мелкие

- `pom.xml` — `jackson-databind` только в `dependencyManagement`.
- `module-info.java` — `jdk.httpserver` **уже убран** (#34 ✅); `jdk.jsobject` deprecated с JDK 24.
- `README.md` — markdown-разметка в «Downloading models».
- `chat.html` — `<html lang="ru">`, UI английский.
- `application.properties` — system prompt русский, остальное английское.
- `ChatJsBridge.deleteMessage` — нет blank-check.
- `OllamaLlmService.openTagsConnection` — нет `Accept: application/json`.
- `ChatExporter.escapeHtml` / `roleHeader` — нет изолированных тестов.

---

## 10. Состояние тестов

**Отлично:**
- `ChatSessionTest` — real threading, latches, все ветки. ~95%.
- `OllamaLlmServiceTest` — `StubHttpServer` на `ServerSocket` (не `jdk.httpserver`). Покрывает `isAvailable` (200/500/404/refused), `listModels` (parse/empty/500/malformed/refused), `switchModel` (valid/null/blank), `rebuildModel` (keeps/uses-latest), `askStreaming` (accumulation/tokens/error). ~90%.
- `HistoryEditorTest`, `ChatDispatcherTest`, `AppConfigTest`, `ChatExporterTest`, `MarkdownRendererTest`, `ErrorMessagesTest`, `RequestHistoryBuilderTest`, `ChatSearchServiceTest`, `AppSettingsTest`, `UrlParserTest` — всё покрыто.

**Дыры:**

| # | Тест | Приоритет |
|---|---|---|
| T0-regression | race `submitStreamingRequest` (P0.1) | 🔴 High |
| 5.1a | `Future.cancel(true)` закрывает HTTP? (P0.2) | 🔴 High |
| T-PDF | `exportPdf` — открыть PDF, извлечь текст (P0.3) | 🔴 High |
| T4 | `AppDefaultsTest` | 🟡 Medium |
| T5 | `UserConfigTest.splitCsv` + concurrent save | 🟡 Medium |
| T6 | `ServerEditDialog.parsePort` + `PromptEditDialog` валидация | 🟡 Medium |
| T8 | `AssetLoaderTest` | 🟡 Medium |
| T9 | `ChatScriptsTest` через mock `WebEngine` | 🟡 Medium |

---

## 11. Актуальный Sprint 5 (с учётом реального master)

| # | Задача | Статус | Оценка |
|---|---|---|---|
| 5.0 | fix race `submitStreamingRequest` | ✅ (PR #55, **проверить regression-тест**) | — |
| 5.1 | `OllamaLlmServiceTest` | ✅ **уже в master** (StubHttpServer на `ServerSocket`) | — |
| 6.16 | drop `requires jdk.httpserver` | ✅ (#34) | — |
| **T0-regression** | regression-тест на race (если нет) | ⚪ Verify | 1-2ч |
| **5.1a** | тест cancel → закрывает HTTP? | ⚪ Todo | 2-3ч |
| **T-PDF** | тест валидности PDF | ⚪ Todo | 2-3ч |
| 5.11 | `UrlParser` + `parsePort` | ⚪ Todo | 3-4ч |
| 5.14 | `ServersRegistry` | ⚪ Todo | 3-4ч |
| 5.15 | `PromptsRegistry` | ⚪ Todo | 3-4ч |
| 5.7 | HTML-кэш | ⚪ Todo | 2-3ч |
| 5.12 | `ChatSearchController` | ⚪ Todo | 3-4ч |
| 5.13 | `ChatExportController` | ⚪ Todo | 2-3ч |
| 5.8 | dirty-flag | ⚪ Todo | 1-2ч |
| 5.9 | кэш лямбд | ⚪ Todo | 1ч |

**Итого: ~22-34ч.**

**Порядок:** T0-regression → 5.1a → T-PDF → 5.11 → 5.14 → 5.15 → 5.7 → 5.12 → 5.13 → 5.8 → 5.9.

---

## 12. Sprint 6 (актуализация)

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| 6.1 | `exportPdf` → try-with-resources + тест PDF | 2-3ч | 🔴 High |
| 6.2 | `UserConfig.save` — atomic move + debounce | 3-4ч | 🟡 Medium |
| 6.3 | F3 (если 5.1a покажет утечку) | 4-6ч | 🔴 High |
| 6.4 | `ChatScriptsTest` | 2-3ч | 🟡 Medium |
| 6.5 | `AssetLoaderTest` | 1-2ч | 🟡 Medium |
| 6.6 | `AppDefaultsTest` | 2-3ч | 🟡 Medium |
| 6.7 | `UserConfigTest` (splitCsv, corrupted, concurrent) | 2-3ч | 🟡 Medium |
| 6.8 | `ChatExporter` edge cases | 1ч | 🟢 Low |
| 6.9 | `OllamaPingTest` — **можно через `OllamaLlmServiceTest.StubHttpServer`** (не `jdk.httpserver`) | 2-3ч | 🟡 Medium |
| 6.10 | `ChatView` декомпозиция | 8-12ч | 🟡 Medium |
| 6.11 | `OllamaHttpClient` | 4-6ч | 🟡 Medium |
| 6.12 | `RequestBuilder` public API | 2-3ч | 🟢 Low |
| 6.13 | `stripMarkdown` AST | 4-6ч | 🟢 Low |
| 6.14 | `UrlParser.host` → null | 1-2ч | 🟢 Low |
| 6.15 | `pom.xml` — явный `jackson-databind` | 0.5ч | 🟢 Low |
| ~~6.16~~ | ~~`jdk.httpserver` из main~~ | ✅ **#34** | — |
| 6.17 | `README` markdown | 0.5ч | 🟢 Low |
| 6.18 | `chat.html` → `lang="en"` | 0.5ч | 🟢 Low |

**Итого Sprint 6: ~22-35ч** (без 6.16).

---

## 13. Sprint 7 (новый)

| # | Задача | Оценка |
|---|---|---|
| 7.1 | `AppConfig` декомпозиция (после 5.14/5.15) | 6-8ч |
| 7.2 | `ChatView` → Presenter / ViewController | 8-12ч |
| 7.3 | `UserConfig` → `PropertiesStore` + facade | 3-4ч |
| 7.4 | `stripMarkdown` CommonMark AST | 4-6ч |
| 7.5 | `submitStreamingRequest` → `CompletableFuture` | 2-3ч |
| 7.6 | F12/F13 Model Manager | 10-14ч |
| 7.7 | F20 SQLite infrastructure | 4-6ч |

**Итого: ~37-53ч.**

---

## 14. Целевые метрики

| Метрика | Сейчас | После Sprint 6 | После Sprint 7 |
|---|---|---|---|
| Тестов | 374 | ~410 | ~450 |
| Coverage | 76.5% | 80%+ | 82%+ |
| Duplications | 0.0% | 0.0% | 0.0% |
| Open issues | 0 | 0 | 0 |
| QG | Passed | Passed | Passed |
| Security | A | A | A |
| LOC | 3.8k | ~3.6k | ~3.4k |
| `ChatView` | ~500 | ~300 | ~150 |
| `AppConfig` | ~450 | ~150 | ~100 |

---

## 15. Итоговые рекомендации

1. **Проверить T0-regression** — если PR #55 не добавил regression-тест на race, добавить (1-2ч).
2. **5.1a** — тест cancel → закрывает HTTP? Если нет — эскалировать F3 (🔴 High).
3. **T-PDF** — тест валидности PDF (2-3ч).
4. **5.11 → 5.14 → 5.15 → 5.7 → 5.12 → 5.13 → 5.8 → 5.9** — строго в этом порядке.

**Не начинать:**
- SQLite / RAG / Model Manager до закрытия Sprint 5.
- `stripMarkdown` AST до Sprint 6+.
- TestFX — рефакторить валидаторы в testable utils.

**Оценка: 8.2/10.** До 9+ не хватает декомпозиции `ChatView`/`AppConfig`, покрытия `service/` (уже закрыто `OllamaLlmServiceTest`), и P0-фиксов (race, HTTP-cancel, PDF).

---

### Примечание про `HttpServer` / `jdk.httpserver`

`OllamaLlmServiceTest` использует **самописный `StubHttpServer` на `ServerSocket`** — он не зависит от `jdk.httpserver` вообще.  
Задача **5.1 закрыта**, `6.16` **закрыта** (#34). В плане остались только реально открытые задачи.