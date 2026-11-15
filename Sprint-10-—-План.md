# 🗓 Sprint 10 — План

**Статус:** ⚪ Planned (начинается после закрытия Sprint 9)  
**Baseline (после Sprint 9):** ~480 тестов · coverage 85%+ · 0 issues · 0 duplications · Sonar QG Passed · SQLite persist работает · `UserConfig` заменён на SQLite  
**Длительность:** ~38–54ч  
**Цель:** закрыть хвосты Sprint 9 (**FTS5**, **Model Manager+**, **presets**), добавить **Multi-chat**, **Dual-LLM**, и Medium/Low из Wiki Features (**F1**, **F3–F8**, **F10**, **F11**).

> **Разбить на 2 подспринта (10a + 10b),** потому что 38–54ч — это 2–3 недели соло-разработки.

---

## 🎯 Приоритеты (High → Low)

### 🔴 High — сначала, крупные фичи

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **10.1** | F23: SQLite FTS5 поиск по всем чатам | 6–8ч | Хвост Sprint 9; без него persist-история плохо ищется |
| **10.2** | F25: Multi-chat (несколько чатов параллельно) | 8–12ч | Основная фича, разблокирует Dual-LLM |
| **10.3** | F26: Dual-LLM (сравнение двух моделей бок-о-бок) | 10–14ч | Ключевой UX для выбора модели |

### 🟡 Medium — следом

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **10.4** | F14: load / unload / keep_alive моделей (если не вошло в Sprint 8/9) | 4–6ч | Хвост Model Manager |
| **10.5** | F19: Model presets (сохранённые конфигурации model + temp + context) | 3–4ч | Хвост Model Manager |
| **10.6** | F1: Presets для system prompt (code reviewer, summarizer, translator, SQL expert) | 2–3ч | Быстрая победа |
| **10.7** | F3: Multi-line input (TextArea с автовысотой) | 3–4ч | Базовый UX |
| **10.8** | F4: Token counting / cost | 4–6ч | Полезно для планирования |

### 🟢 Low — по возможности

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **10.9** | F5: Copy as Markdown / JSON в контекстное меню | 1–2ч | Быстрая победа |
| **10.10** | F6: Auto-scroll toggle (кнопка «↓ New messages») | 2–3ч | UX |
| **10.11** | F7: i18n UI (ResourceBundle ru/en) | 4–6ч | Локализация |
| **10.12** | F8: Advanced search (regex / case / whole word) | 4–6ч | Расширение FTS5 |
| **10.13** | F10: Branching диалога (откат + альтернативная ветка) | 8–12ч | Мощная фича, но Low |
| **10.14** | F11: Hotkeys customization | 3–4ч | UX |

---

## 📅 Порядок работы (строгий)

### Подспринт 10a — High + Medium (первая неделя)

```
10.1 (FTS5) → 10.2 (Multi-chat) → 10.3 (Dual-LLM)
   ↓
10.4 (load/unload) → 10.5 (presets) → 10.6 (system prompt presets)
```

**Итого 10a:** ~32–47ч.

### Подспринт 10b — Medium + Low (вторая неделя)

```
10.7 (Multi-line input) → 10.8 (Token counting)
   ↓
10.9 (Copy) → 10.10 (Auto-scroll) → 10.11 (i18n) → 10.12 (Advanced search)
   ↓
10.13 (Branching) → 10.14 (Hotkeys customization)
```

**Итого 10b:** ~27–42ч.

---

## 📊 Сводка по оценкам

| Фаза | Задачи | Оценка |
|---|---|---|
| 🔴 High — FTS5, Multi-chat, Dual-LLM | 10.1–10.3 | 24–34ч |
| 🟡 Medium — Model Manager+ + базовый UX | 10.4–10.8 | 16–23ч |
| 🟢 Low — Polish | 10.9–10.14 | 22–33ч |
| **Итого** | | **~62–90ч** |

> **Если делать в один спринт:** ~62–90ч — это 4–5 недель соло. **Разбить на 10a + 10b — обязательно.**

---

## 🎯 Рекомендация по разбиению

**Вариант A (Sprint 10 = Medium из Wiki):**
- 10.4–10.8 + 10.9–10.12 → **~25–36ч**.
- 10.1–10.3 + 10.13–10.14 → **Sprint 11** (крупные фичи).

**Вариант B (Sprint 10 = High + Medium из Wiki, разбить на 10a + 10b):**
- **10a:** 10.1–10.6 → **~32–47ч**.
- **10b:** 10.7–10.14 → **~27–42ч**.

**Рекомендую вариант B:** сначала FTS5 + Multi-chat + Dual-LLM, потом Medium/Low polish. Иначе крупные фичи (F25, F26) откладываются на неопределённый срок.

---

## ✅ Definition of Done (для каждой задачи)

1. Issue создан и привязан к milestone `Sprint 10` (или `10a`/`10b`).
2. Ветка от свежего master (после Sprint 9).
3. Код написан и покрыт тестами (coverage не падает).
4. `mvn clean verify` локально зелёный.
5. PR создан с `Closes #NN`.
6. CI на PR зелёный, Sonar QG Passed.
7. Squash and merge.
8. Ветка удалена, CI на master зелёный.

---

## 🎯 Что важно не забыть

- **FTS5 (10.1)** — проверить, что SQLite-драйвер (JDBC) поддерживает FTS5. Если нет — fallback на `LIKE`-поиск.
- **Multi-chat (10.2)** — продумать архитектуру: `ChatSession` уже не один, а `Map<ChatId, ChatSession>`. `ChatView` должен уметь переключаться. Возможно, `ChatView` → `ChatPresenter` (если 7.1 не до конца).
- **Dual-LLM (10.3)** — требует двух `ChatSession` с разными `LlmService`. Подумать, как объединить в `ChatView` (два WebView или один с tabs).
- **Token counting (10.8)** — Ollama возвращает `prompt_eval_count` и `eval_count`. Сохранять в `AIChatMessage` (новое поле).
- **i18n (10.11)** — `ResourceBundle` ru/en. Все строки из `ChatView`, `ChatDialogs`, `SettingsDialog` — вынести в properties.
- **Branching (10.13)** — Low, если время поджимает — на Sprint 11.
- **Auto-scroll (10.10)** — `chat.js` уже имеет `scrollIfAtBottom`. Добавить кнопку «↓ New messages».

---

## 📌 Целевые метрики после Sprint 10

| Метрика | После Sprint 9 | После Sprint 10 |
|---|---|---|
| Тестов | ~480 | ~500 |
| Coverage | 85%+ | 85%+ |
| Duplications | 0.0% | 0.0% |
| QG | Passed | Passed |
| Security | A | A |
| LOC | ~4.4k | ~4.8k |
| `ChatView` | ~150 | ~200 (Dual-LLM табы) |
| `AppConfig` | ~100 | ~100 |
| **FTS5** | ❌ | ✅ |
| **Multi-chat** | ❌ | ✅ |
| **Dual-LLM** | ❌ | ✅ |
| **i18n** | ❌ | ✅ (ru/en) |

---

## 📌 Итог

**Sprint 10 — это «FTS5 + Multi-chat + Dual-LLM + Medium/Low polish».**  
Если выбрать **вариант A** — это **~25–36ч**, но крупные фичи откладываются.  
Если **вариант B** — это **~62–90ч** (два подспринта 10a + 10b), полный Medium из Wiki.

Рекомендую **вариант B** + явно зафиксировать milestone `Sprint 10a` и `Sprint 10b` в GitHub, чтобы PR-ы не смешивались.

**После Sprint 10 закрыто:**
- Sprint 1–5 — базовый чат, LLM, настройки, темы, экспорт, поиск, tech debt.
- Sprint 6–7 — P0-фиксы, рефакторинг God-классов, хрупкие места.
- Sprint 8 — Model Manager, SQLite infrastructure.
- Sprint 9 — persist history, SQLite config, UI past chats.
- Sprint 10 — FTS5, Multi-chat, Dual-LLM, Medium/Low polish.

**Осталось в Full-сценарии:**
- Sprint 11 — Audio (Whisper, TTS, push-to-talk).
- Sprint 12 — MCP + Tools + Vision + Thinking.
- Sprint 13 — Agent mode + Function calling.
- Sprint 14 — Long-term (release workflow, TestFX, docs).