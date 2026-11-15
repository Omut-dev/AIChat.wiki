# 🗓 Sprint 12 — План

**Статус:** ⚪ Planned (начинается после закрытия Sprint 11)  
**Baseline (после Sprint 11):** ~520 тестов · coverage 85%+ · 0 issues · 0 duplications · Sonar QG Passed · Audio (STT + TTS + push-to-talk)  
**Длительность:** ~38–54ч  
**Цель:** закрыть **расширенные возможности LLM** из Wiki Features — MCP (F34–F37), Tools / Function calling (F33), Vision (F38), Thinking mode (F39), JSON mode (F40) + **Audio+**, если Sprint 11 шёл по варианту A.

> **Разбить на 2 подспринта (12a + 12b),** потому что 38–54ч — 2–3 недели соло-разработки.

---

## 🎯 Приоритеты (High → Low)

### 🔴 High — сначала, ключевые фичи

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **12.1** | F33: Function calling / tools | 8–12ч | База для MCP и Agent mode |
| **12.2** | F34: MCP-серверы (подключение, протокол) | 10–14ч | Главная фича расширения LLM |
| **12.3** | F38: Vision (передача изображений в llava / gemma) | 6–8ч | Мультимодальность — тренд 2025–2026 |

### 🟡 Medium — следом

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **12.4** | F35: MCP UI (add / remove / enable) | 4–6ч | Без UI MCP не виден пользователю |
| **12.5** | F36: MCP resources — локальные файлы и папки | 6–8ч | Расширение MCP |
| **12.6** | F39: Thinking mode (deepseek-r1, qwen3) | 4–6ч | Показ reasoning-трейса |
| **12.7** | F40: Structured output / JSON mode (schema-constrained) | 4–6ч | Полезно для tool-use |

### 🟢 Low — по возможности

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **12.8** | F37: MCP prompts (шаблоны от MCP-серверов) | 3–4ч | Расширение MCP |
| **12.9** | Хвосты Sprint 11 (Audio+, если вариант A): `AudioRecorder`, `TtsClient`, `AudioSettingsDialog` | 9–13ч | Добить audio |
| **12.10** | `McpClient` — отдельный класс для MCP-протокола (по аналогии с `OllamaHttpClient`) | 3–4ч | SRP + тестируемость |
| **12.11** | `McpClientTest` — mock JSON-RPC через `StubHttpServer` | 2–3ч | Тестовая дыра |
| **12.12** | `VisionRenderer` — отображение изображений в `chat.js` | 2–3ч | UX для F38 |

---

## 📅 Порядок работы (строгий)

### Подспринт 12a — High + часть Medium (первая неделя)

```
12.1 (F33: Function calling)
   ↓
12.10 (McpClient) → 12.11 (McpClientTest)
   ↓
12.2 (F34: MCP-серверы)
   ↓
12.4 (F35: MCP UI)
```

**Итого 12a:** ~27–39ч.

### Подспринт 12b — Medium + Low (вторая неделя)

```
12.3 (F38: Vision) → 12.12 (VisionRenderer)
   ↓
12.5 (F36: MCP resources)
   ↓
12.6 (F39: Thinking mode) → 12.7 (F40: JSON mode)
   ↓
12.8 (F37: MCP prompts) → 12.9 (хвосты Sprint 11)
```

**Итого 12b:** ~24–34ч.

---

## 📊 Сводка по оценкам

| Фаза | Задачи | Оценка |
|---|---|---|
| 🔴 High — Function calling + MCP + Vision | 12.1–12.3 | 24–34ч |
| 🟡 Medium — MCP UI + resources + Thinking + JSON mode | 12.4–12.7 | 18–26ч |
| 🟢 Low — MCP prompts + хвосты + refactor | 12.8–12.12 | 19–27ч |
| **Итого** | | **~61–87ч** |

> **Если делать в один спринт:** ~61–87ч — это 4–5 недель соло. **Разбить на 12a + 12b — обязательно.**

---

## 🎯 Рекомендация по разбиению

**Вариант A (Sprint 12 = Function calling + MCP базовый):**
- 12.1, 12.2, 12.4, 12.10, 12.11 → **~27–39ч**.
- 12.3, 12.5–12.9, 12.12 → **Sprint 13** (Vision + MCP+ + Thinking + JSON mode).

**Вариант B (Sprint 12 = High + Medium из Wiki, разбить на 12a + 12b):**
- **12a:** 12.1, 12.2, 12.4, 12.10, 12.11 → **~27–39ч**.
- **12b:** 12.3, 12.5–12.9, 12.12 → **~34–48ч**.

**Рекомендую вариант B:** сначала Function calling + MCP (12a), потом Vision + MCP+ + Thinking + JSON mode (12b). Иначе MCP повиснет на неопределённый срок.

---

## ✅ Definition of Done (для каждой задачи)

1. Issue создан и привязан к milestone `Sprint 12` (или `12a`/`12b`).
2. Ветка от свежего master (после Sprint 11).
3. Код написан и покрыт тестами (coverage не падает).
4. `mvn clean verify` локально зелёный.
5. PR создан с `Closes #NN`.
6. CI на PR зелёный, Sonar QG Passed.
7. Squash and merge.
8. Ветка удалена, CI на master зелёный.

---

## 🎯 Что важно не забыть

- **MCP (12.2)** — Model Context Protocol, JSON-RPC. Нужен `McpClient` (12.10) + тесты (12.11). Если MCP-серверы локальные — stdio; если удалённые — SSE / HTTP.
- **Function calling (12.1)** — Ollama поддерживает `tools` в `/api/chat`. Но не все модели умеют. Для llava / gemma — только текст, для qwen2.5 — tools. Проверить совместимость.
- **Vision (12.3)** — llava / gemma поддерживают изображения в `/api/chat` (base64). `AIChatMessage` потребует нового поля `attachments` или `images`.
- **Thinking mode (12.6)** — deepseek-r1 / qwen3 возвращают reasoning в отдельном поле. Показывать в `chat.js` свернутым блоком.
- **JSON mode (12.7)** — Ollama `format: "json"` + schema. `StreamingCallback` должен уметь парсить JSON-объект вместо текста.
- **Audio+ (12.9)** — если Sprint 11 шёл по варианту A, здесь — `AudioRecorder`, `TtsClient`, `AudioSettingsDialog`.
- **i18n** — если 10.11 (F7) уже сделан, все строки MCP UI и Thinking mode идут через `ResourceBundle`.
- **Branching (10.13)** — если не вошёл в Sprint 10, добить здесь (Low).

---

## 📌 Целевые метрики после Sprint 12

| Метрика | После Sprint 11 | После Sprint 12 |
|---|---|---|
| Тестов | ~520 | ~560 |
| Coverage | 85%+ | 86%+ |
| Duplications | 0.0% | 0.0% |
| QG | Passed | Passed |
| Security | A | A |
| LOC | ~5.2k | ~6.0k (+ MCP, Vision, Thinking) |
| `ChatView` | ~200 | ~250 (MCP UI, Vision) |
| `AppConfig` | ~100 | ~120 (MCP config) |
| **Function calling** | ❌ | ✅ |
| **MCP** | ❌ | ✅ |
| **Vision** | ❌ | ✅ |
| **Thinking mode** | ❌ | ✅ |
| **JSON mode** | ❌ | ✅ |

---

## 📌 Итог

**Sprint 12 — это «Function calling + MCP + Vision + Thinking mode + JSON mode».**  
Если выбрать **вариант A** — это **~27–39ч**, но Vision / MCP+ / Thinking / JSON mode откладываются.  
Если **вариант B** — это **~61–87ч** (два подспринта 12a + 12b), полный Medium из Wiki.

Рекомендую **вариант B** + явно зафиксировать milestone `Sprint 12a` и `Sprint 12b` в GitHub, чтобы PR-ы не смешивались.

**После Sprint 12 закрыто:**
- Sprint 1–5 — базовый чат, LLM, настройки, темы, экспорт, поиск, tech debt.
- Sprint 6–7 — P0-фиксы, рефакторинг God-классов, хрупкие места.
- Sprint 8 — Model Manager + SQLite infrastructure.
- Sprint 9 — persist history + SQLite config + UI past chats.
- Sprint 10 — FTS5, Multi-chat, Dual-LLM, Medium/Low polish.
- Sprint 11 — Audio (STT, TTS, push-to-talk).
- Sprint 12 — Function calling + MCP + Vision + Thinking + JSON mode.

**Осталось в Full-сценарии:**
- Sprint 13 — Agent mode + Function calling + multi-modal prompts.
- Sprint 14 — Long-term (release workflow, TestFX, docs).