# 🗓 Sprint 6 — Список задач с оценками и приоритетами

**Статус:** 🟡 NEXT  
**Baseline:** 374 теста · coverage 76.5% · 0 issues · 0 duplications · Sonar QG Passed  
**Длительность:** ~28–40ч (вариант A) / ~43–60ч (вариант B)  
**Цель:** закрыть P0-фиксы, расширить обработку ошибок LLM, разгрузить God-классы, закрыть тестовые дыры.

---

## 📊 Сводная таблица задач

| # | Задача | Приоритет | Оценка | Фаза |
|---|---|---|---|---|
| **6.0** | Расширить `ErrorMessages.humanize` (OOM RAM/VRAM, context, busy, load-failed, disk-full, SSL, DNS) + `log.error` | 🔴 High | 2–3ч | P0/UX |
| **6.1** | Тест `Future.cancel(true)` → закрывает HTTP? | 🔴 High | 2–3ч | P0.2 |
| **6.2** | F3: streaming cancel через HTTP close (если 6.1 покажет утечку) | 🔴 High | 4–6ч | P0.2 |
| **6.3** | `exportPdf` → try-with-resources + T-PDF | 🔴 High | 2–3ч | P0.3 |
| **6.4** | Regression-тест race `submitStreamingRequest` | 🔴 High | 1–2ч | P0.1 |
| **6.5** | `ServersRegistry` — CRUD servers из `AppConfig` | 🟡 Medium | 3–4ч | Рефакторинг |
| **6.6** | `PromptsRegistry` — CRUD prompts из `AppConfig` | 🟡 Medium | 3–4ч | Рефакторинг |
| **6.7** | `ChatSearchController` — search из `ChatView` | 🟡 Medium | 3–4ч | Рефакторинг |
| **6.8** | `ChatExportController` — export из `ChatView` | 🟡 Medium | 2–3ч | Рефакторинг |
| **6.9** | HTML-кэш в `TranscriptJson` по `messageId` | 🟡 Medium | 3–4ч | Оптимизация |
| **6.10** | `UserConfig.save` — atomic move + debounce 500ms | 🟡 Medium | 3–4ч | Оптимизация |
| **6.11** | Dirty-flag snapshot в `HistoryEditor` | 🟢 Low | 1–2ч | Оптимизация |
| **6.12** | Кэш лямбд в `ChatDispatcher` | 🟢 Low | 1ч | Оптимизация |
| **6.13** | `OllamaPingTest` через `StubHttpServer` | 🟢 Low | 2–3ч | Тесты |
| **6.14** | `AppDefaultsTest` — bundled, fallback, invalid | 🟢 Low | 2–3ч | Тесты |
| **6.15** | `UserConfigTest.splitCsv` + corrupted + concurrent | 🟢 Low | 2–3ч | Тесты |
| **6.16** | `ChatScriptsTest` через mock `WebEngine` | 🟢 Low | 2–3ч | Тесты |
| **6.17** | `AssetLoaderTest` — `wrapInHtml`, кэш | 🟢 Low | 1–2ч | Тесты |
| **6.18** | `ChatExporter` edge cases (`escapeHtml`, `roleHeader`) | 🟢 Low | 1ч | Тесты |
| **6.19** | `pom.xml` — явный `jackson-databind` | 🟢 Low | 0.5ч | Мелочь |
| **6.20** | `chat.html` → `<html lang="en">` | 🟢 Low | 0.5ч | Мелочь |
| **6.21** | `README.md` — markdown в «Downloading models» | 🟢 Low | 0.5ч | Мелочь |

---

## 🔴 High — сначала (критично)

### 6.0 — Расширить `ErrorMessages.humanize`
**Оценка:** 2–3ч · **Приоритет:** 🔴 High · **Фаза:** P0/UX

**Что делать:**
- Добавить кейсы: OOM RAM, OOM VRAM, `no CUDA GPU`, context length exceeded, model busy, failed to load model, unsupported model, disk full, HTTP 5xx, SSL/DNS.
- `log.error("LLM error", ex)` в `ChatSession.submitStreamingRequest` (catch).
- Parameterized-тесты в `ErrorMessagesTest` на все кейсы + fallback.

**Зачем:** закрывает вчерашний OOM-кейс + 90% UX-проблем.

**Файлы:** `ErrorMessages.java`, `ChatSession.java`, `ErrorMessagesTest.java`.

---

### 6.1 — Тест `Future.cancel(true)` → закрывает HTTP?
**Оценка:** 2–3ч · **Приоритет:** 🔴 High · **Фаза:** P0.2

**Что делать:**
- Тест: мок `StreamingChatModel.chat(...)` блокируется.
- `cancelCurrentRequest()` → `onToken` не приходит, `latch` освобождён.
- Проверить, закрывается ли HTTP (если мок — `InputStream` не открыт, но проверить через рефлексию / мок-счётчик).

**Зачем:** без него не знаем, нужен ли F3.

**Файлы:** `ChatSessionTest.java` (новый nested `CancelHttp`), `OllamaLlmServiceTest.java`.

---

### 6.2 — F3: streaming cancel через HTTP close
**Оценка:** 4–6ч · **Приоритет:** 🔴 High · **Фаза:** P0.2

**Что делать:**
- Если 6.1 показал утечку — перейти на ручной HTTP-клиент (`/api/chat` с `stream: true`).
- Закрыть `InputStream` при `cancelCurrentRequest`.
- Fallback: если LangChain4j даёт `Closeable` — использовать.

**Зачем:** каждая отмена = утечка до timeout.

**Зависимости:** 6.1 (только если 6.1 показал утечку).

**Файлы:** `OllamaLlmService.java`, `ChatSession.java`.

---

### 6.3 — `exportPdf` → try-with-resources + T-PDF
**Оценка:** 2–3ч · **Приоритет:** 🔴 High · **Фаза:** P0.3

**Что делать:**
- `try (OutputStream out = Files.newOutputStream(file)) { PdfWriter.getInstance(doc, out); ... }`.
- Тест: открыть PDF через OpenPDF reader, извлечь текст, проверить наличие ролей.

**Зачем:** leak `OutputStream` + нет теста валидности PDF.

**Файлы:** `ChatExporter.java`, `ChatExporterTest.java`.

---

### 6.4 — Regression-тест race `submitStreamingRequest`
**Оценка:** 1–2ч · **Приоритет:** 🔴 High · **Фаза:** P0.1

**Что делать:**
- Если PR #55 не добавил regression-тест — добавить.
- Сценарий: блокирующий `askStreaming`, `send()`, `cancelCurrentRequest()`, проверить `future.isCancelled()`.

**Зачем:** закрыть P0.1 навсегда.

**Файлы:** `ChatSessionTest.java` (новый nested `Race`).

---

**Итого High:** ~11–17ч.

---

## 🟡 Medium — следом (рефакторинг и оптимизация)

### 6.5 — `ServersRegistry`
**Оценка:** 3–4ч · **Приоритет:** 🟡 Medium

Вынести CRUD servers из `AppConfig` (~450 строк) в `ServersRegistry`.  
**Файлы:** `ServersRegistry.java`, `AppConfig.java`, `ServersRegistryTest.java`.

### 6.6 — `PromptsRegistry`
**Оценка:** 3–4ч · **Приоритет:** 🟡 Medium

Вынести CRUD prompts из `AppConfig` в `PromptsRegistry`.  
**Зависимости:** 6.5.  
**Файлы:** `PromptsRegistry.java`, `AppConfig.java`, `PromptsRegistryTest.java`.

### 6.7 — `ChatSearchController`
**Оценка:** 3–4ч · **Приоритет:** 🟡 Medium

Вынести search из `ChatView` (~500 строк) в `ChatSearchController`.  
**Файлы:** `ChatSearchController.java`, `ChatView.java`, `ChatSearchControllerTest.java`.

### 6.8 — `ChatExportController`
**Оценка:** 2–3ч · **Приоритет:** 🟡 Medium

Вынести export из `ChatView` в `ChatExportController`.  
**Зависимости:** 6.7.  
**Файлы:** `ChatExportController.java`, `ChatView.java`, `ChatExportControllerTest.java`.

### 6.9 — HTML-кэш в `TranscriptJson`
**Оценка:** 3–4ч · **Приоритет:** 🟡 Medium

Кэшировать `renderToHtml` по `messageId`.  
**Файлы:** `TranscriptJson.java`.

### 6.10 — `UserConfig.save` — atomic move + debounce
**Оценка:** 3–4ч · **Приоритет:** 🟡 Medium

- `ATOMIC_MOVE` с fallback.
- Debounce 500ms (batch save).

**Файлы:** `UserConfig.java`.

**Итого Medium:** ~17–23ч.

---

## 🟢 Low — по мере времени (тестовые дыры и мелочи)

| # | Задача | Оценка |
|---|---|---|
| 6.11 | Dirty-flag snapshot в `HistoryEditor` | 1–2ч |
| 6.12 | Кэш лямбд в `ChatDispatcher` | 1ч |
| 6.13 | `OllamaPingTest` через `StubHttpServer` | 2–3ч |
| 6.14 | `AppDefaultsTest` | 2–3ч |
| 6.15 | `UserConfigTest.splitCsv` + corrupted + concurrent | 2–3ч |
| 6.16 | `ChatScriptsTest` через mock `WebEngine` | 2–3ч |
| 6.17 | `AssetLoaderTest` | 1–2ч |
| 6.18 | `ChatExporter` edge cases | 1ч |
| 6.19 | `pom.xml` — явный `jackson-databind` | 0.5ч |
| 6.20 | `chat.html` → `lang="en"` | 0.5ч |
| 6.21 | `README.md` — markdown | 0.5ч |

**Итого Low:** ~15–20ч.

---

## 📅 Порядок работы (строгий)

```
6.0 (ErrorMessages) → 6.1 (cancel test) → 6.2 (F3, если нужно)
   ↓
6.3 (T-PDF) → 6.4 (regression)
   ↓
6.5 → 6.6 → 6.7 → 6.8
   ↓
6.9 → 6.10
   ↓
6.11 → 6.12 → 6.13…6.21 (по мере времени)
```

**Зависимости:**
- **6.2** зависит от **6.1** (если HTTP закрывается — 6.2 не нужен).
- **6.6** зависит от **6.5**.
- **6.8** зависит от **6.7**.
- **6.0** — независимая, делать первой.

---

## 📊 Сводка по фазам

| Фаза | Задачи | Оценка |
|---|---|---|
| 🔴 High — P0 + ErrorMessages | 6.0–6.4 | 11–17ч |
| 🟡 Medium — Рефакторинг + UI | 6.5–6.10 | 17–23ч |
| 🟢 Low — Тестовые дыры | 6.11–6.21 | 15–20ч |
| **Итого** | | **~43–60ч** |

**Вариант A (High + Medium):** ~28–40ч (Low → Sprint 7).  
**Вариант B (полный, разбить на 6a + 6b):** ~43–60ч (6a: High + рефакторинг, 6b: тестовые дыры + мелочи).

---

## 🎯 Рекомендация

**Вариант A:** 6.0–6.10 (~28–40ч), Low (6.11–6.21) — в Sprint 7 (вместе с God-классами).

**Почему:**
- 6.0 (ErrorMessages) — UX, делать первой.
- 6.1 + 6.2 — закрыть P0.2 (cancel).
- 6.3 — закрыть P0.3 (PDF).
- 6.4 — закрыть P0.1 (race).
- 6.5–6.8 — разгрузить `AppConfig` / `ChatView`.
- 6.9–6.10 — оптимизация.

**Low** (6.11–6.21) — это тестовые дыры и мелочи; они не блокируют P0, но важны. Логичнее сделать их в Sprint 7, когда God-классы уже разгружены и тестов станет больше.

---

## ✅ Definition of Done (для каждой задачи)

1. Issue создан и привязан к milestone `Sprint 6`.
2. Ветка от свежего master.
3. Код написан и покрыт тестами (coverage не падает).
4. `mvn clean verify` локально зелёный.
5. PR создан с `Closes #NN`.
6. CI на PR зелёный, Sonar QG Passed.
7. Squash and merge.
8. Ветка удалена, CI на master зелёный.

---

## 📌 Итог

**Sprint 6 = P0-фиксы + ErrorMessages + рефакторинг.**  
**~28–40ч** (вариант A), **~43–60ч** (вариант B).

**Ключевое изменение:** **6.0 (ErrorMessages)** — High, первая задача. Закрывает OOM-кейс и 90% UX-проблем.