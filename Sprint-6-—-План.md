# 🗓 Sprint 6 — План

**Статус:** 🟡 NEXT  
**Baseline:** 374 теста · coverage 76.5% · 0 issues · 0 duplications · Sonar QG Passed  
**Длительность:** ~28–42ч  
**Цель:** закрыть P0-хвосты из ревью, разгрузить God-классы, ускорить UI, закрыть тестовые дыры.

---

## 🎯 Приоритеты (High → Low)

### 🔴 High — сначала, критично для стабильности

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **6.1** | Тест `Future.cancel(true)` → закрывает ли HTTP? (5.1a из ревью) | 2–3ч | P0.2: если нет — утечка на каждый Stop |
| **6.2** | F3: streaming cancel через HTTP close (если 6.1 покажет утечку) | 4–6ч | P0.2: утечка соединения |
| **6.3** | `ChatExporter.exportPdf` → try-with-resources + тест валидности PDF (T-PDF) | 2–3ч | P0.3: leak `OutputStream` + нет теста |
| **6.4** | Regression-тест race в `submitStreamingRequest` (если в PR #55 нет) | 1–2ч | P0.1: race между submit и `currentRequest.set` |

### 🟡 Medium — рефакторинг и оптимизация UI

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **6.5** | `ServersRegistry` — вынести CRUD servers из `AppConfig` | 3–4ч | SRP: `AppConfig` ~450 строк |
| **6.6** | `PromptsRegistry` — вынести CRUD prompts из `AppConfig` | 3–4ч | SRP: после 6.5 — ~150 строк |
| **6.7** | `ChatSearchController` — вынести поиск из `ChatView` | 3–4ч | SRP: `ChatView` ~500 строк |
| **6.8** | `ChatExportController` — вынести экспорт из `ChatView` | 2–3ч | SRP: после 6.7 — ~300 строк |
| **6.9** | HTML-кэш в `TranscriptJson` по `messageId` | 3–4ч | Производительность на длинных чатах |
| **6.10** | `UserConfig.save` — atomic move + debounce 500ms | 3–4ч | P1.1: 5 записей файла на `addServer` |

### 🟢 Low — мелкие улучшения и тестовые дыры

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **6.11** | Dirty-flag snapshot в `HistoryEditor` | 1–2ч | Оптимизация рендера |
| **6.12** | Кэш лямбд в `ChatDispatcher` | 1ч | Оптимизация dispatch |
| **6.13** | `OllamaPingTest` через `OllamaLlmServiceTest.StubHttpServer` | 2–3ч | Тестовая дыра T8-подобная |
| **6.14** | `AppDefaultsTest` — bundled, fallback, invalid | 2–3ч | Тестовая дыра T4 |
| **6.15** | `UserConfigTest.splitCsv` + corrupted + concurrent | 2–3ч | Тестовая дыра T5 |
| **6.16** | `ChatScriptsTest` через mock `WebEngine` | 2–3ч | Тестовая дыра T9 |
| **6.17** | `AssetLoaderTest` — `wrapInHtml`, кэш | 1–2ч | Тестовая дыра T8 |
| **6.18** | `ChatExporter` edge cases: `escapeHtml`, `roleHeader` | 1ч | Тестовая дыра T-PDF-доп |
| **6.19** | `pom.xml` — явный `jackson-databind` в `<dependencies>` | 0.5ч | P2.5 |
| **6.20** | `chat.html` → `<html lang="en">` | 0.5ч | P2.7 |
| **6.21** | `README.md` — markdown в «Downloading models» | 0.5ч | P2.6 |

---

## 📅 Порядок работы (строгий)

```
6.1 (5.1a) → 6.2 (F3, если нужно) → 6.3 (T-PDF) → 6.4 (regression)
   ↓
6.5 → 6.6 → 6.7 → 6.8
   ↓
6.9 → 6.10
   ↓
6.11 → 6.12 → 6.13…6.21 (по мере времени)
```

**Зависимости:**
- **6.2** зависит от результата **6.1**. Если HTTP закрывается — 6.2 не нужен, но записать это в PR/issue.
- **6.6** зависит от **6.5** (общий рефактор `AppConfig`).
- **6.8** зависит от **6.7** (общий рефактор `ChatView`).
- **6.9, 6.10, 6.11, 6.12** — независимые, можно параллелить.

---

## 📊 Сводка по оценкам

| Фаза | Задачи | Оценка |
|---|---|---|
| 🔴 P0-фиксы и тесты | 6.1–6.4 | 9–14ч |
| 🟡 Рефакторинг + UI | 6.5–6.10 | 17–22ч |
| 🟢 Тестовые дыры и мелочи | 6.11–6.21 | 12–18ч |
| **Итого** | | **~38–54ч** (с учётом 6.2) |

> **Без 6.2** (если 6.1 покажет, что HTTP закрывается): **~34–48ч**.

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

## 🎯 Что важно не забыть

- **Не начинать SQLite / RAG / Model Manager** до закрытия Sprint 6. Это Sprint 7+.
- **Не начинать `stripMarkdown` AST** (7.4) — работает, но хрупко; Low.
- **Не делать `ChatView` полную MVC-декомпозицию** (7.2) — сначала `ChatSearchController` / `ChatExportController`, остальное в Sprint 7.
- **Не забыть регрессионный тест на race** (6.4), даже если PR #55 его не добавил.
- **`OllamaPingTest`** делать через `OllamaLlmServiceTest.StubHttpServer`, а не `jdk.httpserver` — #34 его убрал, и он не нужен.