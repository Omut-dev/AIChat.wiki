# 🗓 Sprint 6 — План (обновлённый)

**Статус:** 🟡 NEXT  
**Baseline:** 374 теста · coverage 76.5% · 0 issues · 0 duplications · Sonar QG Passed  
**Длительность:** ~36–51ч  
**Цель:** закрыть P0-фиксы из ревью, разгрузить God-классы, расширить обработку ошибок LLM, закрыть тестовые дыры.

---

## 🎯 Приоритеты (High → Low)

### 🔴 High — сначала, критично для UX и стабильности

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **6.0** | **Расширить `ErrorMessages.humanize`** — OOM (RAM/VRAM), context length, model-busy, model-load-failed, disk-full, SSL, DNS + `log.error("LLM error", ex)` в `ChatSession` | 2–3ч | Вчерашний кейс OOM + 90% UX-проблем |
| **6.1** | Тест `Future.cancel(true)` → закрывает HTTP? (5.1a) | 2–3ч | P0.2: если нет — утечка на каждый Stop |
| **6.2** | F3: streaming cancel через HTTP close (если 6.1 покажет утечку) | 4–6ч | P0.2: утечка соединения |
| **6.3** | `ChatExporter.exportPdf` → try-with-resources + T-PDF | 2–3ч | P0.3: leak `OutputStream` + нет теста |
| **6.4** | Regression-тест race `submitStreamingRequest` | 1–2ч | P0.1: race между submit и `currentRequest.set` |

**Итого High:** ~11–17ч.

### 🟡 Medium — рефакторинг и оптимизация UI

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **6.5** | `ServersRegistry` — вынести CRUD servers из `AppConfig` | 3–4ч | SRP: `AppConfig` ~450 строк |
| **6.6** | `PromptsRegistry` — вынести CRUD prompts из `AppConfig` | 3–4ч | SRP: после 6.5 — ~150 строк |
| **6.7** | `ChatSearchController` — вынести search из `ChatView` | 3–4ч | SRP: `ChatView` ~500 строк |
| **6.8** | `ChatExportController` — вынести export из `ChatView` | 2–3ч | SRP: после 6.7 — ~300 строк |
| **6.9** | HTML-кэш в `TranscriptJson` по `messageId` | 3–4ч | Производительность на длинных чатах |
| **6.10** | `UserConfig.save` — atomic move + debounce 500ms | 3–4ч | P1.1: 5 записей файла на `addServer` |

**Итого Medium:** ~17–23ч.

### 🟢 Low — тестовые дыры и мелочи

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **6.11** | Dirty-flag snapshot в `HistoryEditor` | 1–2ч | Оптимизация рендера |
| **6.12** | Кэш лямбд в `ChatDispatcher` | 1ч | Оптимизация dispatch |
| **6.13** | `OllamaPingTest` через `OllamaLlmServiceTest.StubHttpServer` | 2–3ч | Тестовая дыра |
| **6.14** | `AppDefaultsTest` — bundled, fallback, invalid | 2–3ч | Тестовая дыра |
| **6.15** | `UserConfigTest.splitCsv` + corrupted + concurrent | 2–3ч | Тестовая дыра |
| **6.16** | `ChatScriptsTest` через mock `WebEngine` | 2–3ч | Тестовая дыра |
| **6.17** | `AssetLoaderTest` — `wrapInHtml`, кэш | 1–2ч | Тестовая дыра |
| **6.18** | `ChatExporter` edge cases (`escapeHtml`, `roleHeader`) | 1ч | Тестовая дыра |
| **6.19** | `pom.xml` — явный `jackson-databind` в `<dependencies>` | 0.5ч | P2.5 |
| **6.20** | `chat.html` → `<html lang="en">` | 0.5ч | P2.7 |
| **6.21** | `README.md` — markdown в «Downloading models» | 0.5ч | P2.6 |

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
- **6.2** зависит от **6.1**. Если HTTP закрывается — 6.2 не нужен, зафиксировать в PR.
- **6.6** зависит от **6.5** (общий рефактор `AppConfig`).
- **6.8** зависит от **6.7** (общий рефактор `ChatView`).
- **6.9, 6.10, 6.11, 6.12** — независимые.
- **6.0** — независимая, делать первой (UX).

---

## 📊 Сводка по оценкам

| Фаза | Задачи | Оценка |
|---|---|---|
| 🔴 High — P0-фиксы + ErrorMessages | 6.0–6.4 | 11–17ч |
| 🟡 Medium — Рефакторинг + UI | 6.5–6.10 | 17–23ч |
| 🟢 Low — Тестовые дыры и мелочи | 6.11–6.21 | 15–20ч |
| **Итого** | | **~43–60ч** |

> **С учётом 6.0:** Sprint 6 растягивается до **~43–60ч** (было ~34–48ч). Если время поджимает — вынести **6.11–6.21** в Sprint 7, оставить **6.0–6.10** (~28–40ч).

---

## 🎯 Рекомендация по разбиению

**Вариант A (Sprint 6 = High + Medium, без Low):**
- 6.0–6.10 → **~28–40ч**.
- 6.11–6.21 → **Sprint 7** (вместе с God-классами).

**Вариант B (Sprint 6 = полный, разбить на 6a + 6b):**
- **6a:** 6.0–6.4 + 6.5–6.8 → **~24–35ч**.
- **6b:** 6.9–6.21 → **~20–28ч**.

**Рекомендую вариант A:** сначала P0-фиксы + ErrorMessages + рефакторинг God-классов. Тестовые дыры — в Sprint 7.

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

### Дополнительно для 6.0

- Parameterized-тест в `ErrorMessagesTest` на все новые кейсы (OOM RAM, OOM VRAM, context, busy, load-failed, disk-full, SSL, DNS, fallback).
- `log.error("LLM error", ex)` в `ChatSession.submitStreamingRequest` (catch).
- Проверить, что OOM-сообщение **не** содержит стектрейс, но содержит actionable hint («try a smaller model»).

---

## 🎯 Что важно не забыть

- **6.0 (ErrorMessages)** — делать **первой**, до всех P0. Это UX, который пользователь видит первым. Вчерашний кейс OOM — ровно то, что должно быть покрыто.
- **6.2 (F3)** — не начинать до **6.1**. Если HTTP закрывается — 6.2 не нужен, записать в PR «not needed, verified by 6.1».
- **Не начинать SQLite / RAG / Model Manager** до закрытия Sprint 6. Это Sprint 7+.
- **Не начинать `stripMarkdown` AST** (7.11) — работает, но хрупко; Low.
- **`OllamaPingTest`** делать через `OllamaLlmServiceTest.StubHttpServer`, а не `jdk.httpserver` — #34 его убрал.
- **`ChatView` полную MVC-декомпозицию** (7.1) — не в Sprint 6; здесь только `ChatSearchController` (6.7) и `ChatExportController` (6.8).

---

## 📌 Целевые метрики после Sprint 6

| Метрика | Сейчас | После Sprint 6 (вариант A) |
|---|---|---|
| Тестов | 374 | ~410 |
| Coverage | 76.5% | 80%+ |
| Duplications | 0.0% | 0.0% |
| Open issues | 0 | 0 |
| QG | Passed | Passed |
| Security | A | A |
| LOC | 3.8k | ~3.6k |
| `ChatView` | ~500 | ~300 |
| `AppConfig` | ~450 | ~150 |
| **ErrorMessages** | 3 кейса | 12+ кейсов (OOM, context, busy, …) |
| **HTTP-cancel** | ❌ утечка | ✅ закрыто (или verified) |
| **PDF** | ❌ leak | ✅ try-with-resources + тест |

---

## 📌 Итог

**Sprint 6 — это «P0-фиксы + ErrorMessages + рефакторинг God-классов».**  
Если выбрать **вариант A** — это **~28–40ч**, безопасно и предсказуемо.  
Если **вариант B** — это **~43–60ч** (два подспринта 6a + 6b), но с тестовыми дырами.

Рекомендую **вариант A** + выделить **Sprint 7** под хвосты (6.11–6.21) + God-классы (`ChatView` → MVC, `AppConfig` → `SettingsResolver`).

**Ключевое изменение по сравнению с прошлым планом:** добавлена **6.0 — ErrorMessages** (High, 2–3ч), которая закрывает вчерашний кейс OOM и 90% UX-проблем.