# 🗓 Sprint 8 — План

**Статус:** ⚪ Planned (начинается после закрытия Sprint 7)  
**Baseline (после Sprint 7):** ~430 тестов · coverage 82%+ · 0 issues · 0 duplications · Sonar QG Passed · `ChatView` ~150 · `AppConfig` ~100  
**Длительность:** ~18–26ч  
**Цель:** закрыть High-фичи из Wiki — **Model Manager** (F12–F14) и **SQLite infrastructure** (F20), чтобы разблокировать persist истории и Model presets.

---

## 🎯 Приоритеты (High → Low)

### 🔴 High — сначала, критично для разблокировки следующих спринтов

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **8.1** | F12: список доступных моделей (`/api/tags`) в UI | 4–6ч | Без него Model Manager не существует |
| **8.2** | F13: pull / delete / show info модели | 6–8ч | Основной пользовательский сценарий |
| **8.3** | F20: SQLite infrastructure + миграции схемы | 4–6ч | Разблокирует F21 (persist history) в Sprint 9 |

### 🟡 Medium — если останется время

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **8.4** | F14: load / unload / keep_alive для работающих моделей | 4–6ч | Оптимизация памяти GPU |
| **8.5** | F19: Model presets (сохранённые конфигурации model + temperature + context) | 3–4ч | Связка Model Manager + AppConfig |

### 🟢 Low — по возможности

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **8.6** | `OllamaHttpClient` — добавить методы `pullModel` / `deleteModel` / `showModel` | 1–2ч | Задел для 8.1–8.4 |
| **8.7** | `OllamaPullProgress` — streaming progress bar при pull | 2–3ч | UX-улучшение для 8.2 |
| **8.8** | `ModelInfoDialog` — отображение `modelfile` / `template` / `system` | 2–3ч | UX-улучшение для 8.2 |
| **8.9** | `ModelManagerController` — отдельный контроллер для Model Manager UI (по аналогии с `ChatSearchController`) | 3–4ч | SRP + подготовка к 8.2 |

---

## 📅 Порядок работы (строгий)

```
8.6 (OllamaHttpClient methods) → 8.1 (F12: list models)
   ↓
8.8 (ModelInfoDialog) → 8.2 (F13: pull / delete / info)
   ↓
8.3 (F20: SQLite infrastructure)
   ↓
8.4 (F14: load / unload / keep_alive)
   ↓
8.5 (F19: Model presets)
   ↓
8.7 (OllamaPullProgress) → 8.9 (ModelManagerController)
```

**Зависимости:**
- **8.1** зависит от **8.6** (`OllamaHttpClient.listModels` уже есть из Sprint 7? Если нет — добавить).
- **8.2** зависит от **8.6** (`pullModel` / `deleteModel` / `showModel`).
- **8.3** — независимая, можно делать параллельно 8.1–8.2.
- **8.4** зависит от **8.6** (`loadModel` / `unloadModel`).
- **8.5** зависит от **8.1** + `AppConfig` (после Sprint 6/7).
- **8.7** зависит от **8.2**.
- **8.8** зависит от **8.2**.
- **8.9** зависит от **8.1–8.5** (когда UI-компоненты уже есть).

---

## 📊 Сводка по оценкам

| Фаза | Задачи | Оценка |
|---|---|---|
| 🔴 High — Model Manager + SQLite | 8.1–8.3 | 14–20ч |
| 🟡 Medium — load / unload + presets | 8.4–8.5 | 7–10ч |
| 🟢 Low — UX + refactor | 8.6–8.9 | 8–12ч |
| **Итого** | | **~29–42ч** |

> Если **8.4 + 8.5** вынести в Sprint 9 (как «Model Manager+»), то Sprint 8 сокращается до **~22–32ч** — чистый Model Manager + SQLite infrastructure.

---

## 🎯 Рекомендация по разбиению

**Вариант A (Sprint 8 = Model Manager + SQLite, без излишеств):**
- 8.1, 8.2, 8.3, 8.6 → **~16–22ч**.
- 8.4, 8.5, 8.7, 8.8, 8.9 → **Sprint 9** (Model Manager+).

**Вариант B (Sprint 8 = Model Manager + SQLite + load/unload + presets):**
- 8.1–8.5 + 8.6 → **~23–32ч**.
- 8.7, 8.8, 8.9 → **Sprint 9** (UX-polish).

**Рекомендую вариант A:** сначала — минимально рабочий Model Manager + SQLite infrastructure. Потом — load / unload / keep_alive / presets, когда базовая часть уже стабильна.

---

## ✅ Definition of Done (для каждой задачи)

1. Issue создан и привязан к milestone `Sprint 8`.
2. Ветка от свежего master (после Sprint 7).
3. Код написан и покрыт тестами (coverage не падает).
4. `mvn clean verify` локально зелёный.
5. PR создан с `Closes #NN`.
6. CI на PR зелёный, Sonar QG Passed.
7. Squash and merge.
8. Ветка удалена, CI на master зелёный.

---

## 🎯 Что важно не забыть

- **Не начинать RAG (F27–F29) до закрытия SQLite infrastructure (8.3).** RAG использует SQLite для индексов.
- **Не начинать F21 (persist history) до закрытия 8.3.** Это Sprint 9.
- **`OllamaHttpClient`** — если его нет после Sprint 7, добавить (8.6). Это разблокирует 8.1, 8.2, 8.4.
- **Streaming pull progress (8.7)** — не блокер; можно отложить до Sprint 9.
- **Model presets (8.5)** — Low, если время поджимает — оставить на Sprint 9.

---

## 📌 Целевые метрики после Sprint 8

| Метрика | После Sprint 7 | После Sprint 8 |
|---|---|---|
| Тестов | ~430 | ~450 |
| Coverage | 82%+ | 84%+ |
| Duplications | 0.0% | 0.0% |
| QG | Passed | Passed |
| Security | A | A |
| LOC | ~3.4k | ~3.8k (+ Model Manager UI) |
| `ChatView` | ~150 | ~150 (Model Manager — отдельный контроллер) |
| `AppConfig` | ~100 | ~100 |

---

## 📌 Итог

**Sprint 8 — это «Model Manager + SQLite infrastructure».**  
Если выбрать **вариант A** — это **~16–22ч**, безопасно и предсказуемо.  
Если **вариант B** — это **~23–32ч**, но с load/unload и presets.

Рекомендую **вариант A** + выделить **Sprint 9** под Model Manager+ (F14, F19) и SQLite persist (F21–F24).