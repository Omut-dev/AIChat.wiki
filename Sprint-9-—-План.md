# 🗓 Sprint 9 — План

**Статус:** ⚪ Planned (начинается после закрытия Sprint 8)  
**Baseline (после Sprint 8):** ~450 тестов · coverage 84%+ · 0 issues · 0 duplications · Sonar QG Passed  
**Длительность:** ~30–44ч  
**Цель:** закрыть **High-фичи** из Wiki — persist истории (F21), SQLite config (F22), FTS5 поиск (F23), UI прошлых чатов (F24), плюс **Model Manager+** (F14, F19), если не вошло в Sprint 8.

---

## 🎯 Приоритеты (High → Low)

### 🔴 High — сначала, критично для UX

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **9.1** | F21: SQLite persist истории чатов | 8–12ч | Закрыл приложение — чат потерян. Persist — базовый UX |
| **9.2** | F24: UI список прошлых чатов + загрузка | 6–8ч | Без UI persist не виден пользователю |
| **9.3** | F22: SQLite замена `UserConfig` | 6–8ч | Один источник правды для настроек |

### 🟡 Medium — если останется время

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **9.4** | F23: SQLite FTS5 поиск по всем чатам | 6–8ч | Мощный поиск, но не блокер |
| **9.5** | F14: load / unload / keep_alive моделей | 4–6ч | Если не вошло в Sprint 8 |
| **9.6** | F19: Model presets | 3–4ч | Если не вошло в Sprint 8 |

### 🟢 Low — по возможности

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **9.7** | `ChatStore` — отдельный класс для SQLite-операций (по аналогии с `UserConfig`) | 3–4ч | SRP + тестируемость |
| **9.8** | `ChatStoreTest` — миграции, CRUD, corrupted DB | 3–4ч | Тестовая дыра |
| **9.9** | `ChatListController` — отдельный контроллер для UI списка | 2–3ч | SRP + подготовка к Multi-chat (Sprint 10) |
| **9.10** | `FtsSearchService` — обёртка над FTS5 | 2–3ч | SRP + тестируемость |

---

## 📅 Порядок работы (строгий)

```
9.3 (F22: SQLite config) → 9.1 (F21: persist history)
   ↓
9.7 (ChatStore) → 9.8 (ChatStoreTest)
   ↓
9.2 (F24: UI past chats) → 9.9 (ChatListController)
   ↓
9.4 (F23: FTS5) → 9.10 (FtsSearchService)
   ↓
9.5 (F14: load/unload) → 9.6 (F19: presets)
```

**Зависимости:**
- **9.1** зависит от **9.3** (SQLite config должен уже работать).
- **9.2** зависит от **9.1** (нужны persisted chats).
- **9.4** зависит от **9.1** (FTS5 индексирует persisted chats).
- **9.5, 9.6** — независимые, можно параллельно.
- **9.7, 9.8** — параллельно 9.1.
- **9.9** — параллельно 9.2.
- **9.10** — параллельно 9.4.

---

## 📊 Сводка по оценкам

| Фаза | Задачи | Оценка |
|---|---|---|
| 🔴 High — Persist + UI | 9.1–9.3 | 20–28ч |
| 🟡 Medium — FTS5 + Model Manager+ | 9.4–9.6 | 13–18ч |
| 🟢 Low — Refactor + tests | 9.7–9.10 | 10–14ч |
| **Итого** | | **~43–60ч** |

> Если **9.4–9.6** вынести в Sprint 10 (как «Persist+»), то Sprint 9 сокращается до **~30–42ч** — чистый «persist history + config».

---

## 🎯 Рекомендация по разбиению

**Вариант A (Sprint 9 = Persist + Config, без излишеств):**
- 9.1, 9.2, 9.3, 9.7, 9.8, 9.9 → **~28–39ч**.
- 9.4, 9.5, 9.6, 9.10 → **Sprint 10** (Persist+).

**Вариант B (Sprint 9 = Persist + Config + FTS5 + Model Manager+):**
- 9.1–9.6 + 9.7–9.10 → **~43–60ч** (растягивается на 2 спринта).

**Рекомендую вариант A:** сначала — persist истории, замена `UserConfig`, UI прошлых чатов. Это база. Потом — FTS5, Model Manager+, presets.

---

## ✅ Definition of Done (для каждой задачи)

1. Issue создан и привязан к milestone `Sprint 9`.
2. Ветка от свежего master (после Sprint 8).
3. Код написан и покрыт тестами (coverage не падает).
4. `mvn clean verify` локально зелёный.
5. PR создан с `Closes #NN`.
6. CI на PR зелёный, Sonar QG Passed.
7. Squash and merge.
8. Ветка удалена, CI на master зелёный.

---

## 🎯 Что важно не забыть

- **Не начинать RAG (F27–F29) до закрытия F23 (FTS5).** RAG использует SQLite для индексов.
- **Не начинать Multi-chat (F25) до закрытия F24 (UI past chats).** Multi-chat — расширение UI списка.
- **SQLite миграции** — продумать с самого начала (Liquibase-style или Flyway). Иначе при обновлении схемы будут проблемы.
- **`ChatStore`** — отдельный класс, не смешивать с `UserConfig`. SQLite — отдельный слой.
- **FTS5** — включается отдельным `CREATE VIRTUAL TABLE`, проверить, что SQLite-драйвер (JDBC) поддерживает FTS5.
- **`OllamaHttpClient`** — если 8.6 не закрыт, F14/F19 не начнутся.

---

## 📌 Целевые метрики после Sprint 9

| Метрика | После Sprint 8 | После Sprint 9 |
|---|---|---|
| Тестов | ~450 | ~480 |
| Coverage | 84%+ | 85%+ |
| Duplications | 0.0% | 0.0% |
| QG | Passed | Passed |
| Security | A | A |
| LOC | ~3.8k | ~4.4k (+ ChatStore, ChatListController, FTS5) |
| `ChatView` | ~150 | ~150 (ChatListController — отдельный) |
| `AppConfig` | ~100 | ~100 |
| **Persist** | ❌ | ✅ SQLite |
| **Multi-chat** | ❌ | ⚪ Ready (базовая инфраструктура) |

---

## 📌 Итог

**Sprint 9 — это «Persist history + SQLite config + UI past chats».**  
Если выбрать **вариант A** — это **~28–39ч**, безопасно и предсказуемо.  
Если **вариант B** — это **~43–60ч**, но с FTS5 и Model Manager+.

Рекомендую **вариант A** + выделить **Sprint 10** под FTS5, Model Manager+, presets и Multi-chat.