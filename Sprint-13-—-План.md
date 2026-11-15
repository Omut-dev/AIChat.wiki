# 🗓 Sprint 13 — План

**Статус:** ⚪ Planned (начинается после закрытия Sprint 12)  
**Baseline (после Sprint 12):** ~560 тестов · coverage 86%+ · 0 issues · 0 duplications · Sonar QG Passed · Function calling · MCP · Vision · Thinking mode · JSON mode  
**Длительность:** ~24–36ч  
**Цель:** закрыть **Agent mode** (F43), **Multi-modal prompts** (F41), **Tool-use history** (F42) + добить хвосты Sprint 12, если что-то не вошло.

---

## 🎯 Приоритеты (High → Low)

### 🔴 High — сначала, ключевая фича

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **13.1** | F43: Agent mode — автономное выполнение задач в терминале | 12–16ч | Главная фича Sprint 13, кульминация Tools + MCP |
| **13.2** | `AgentExecutor` — отдельный класс для agent loop (plan → tool → observe → repeat) | 4–6ч | SRP + тестируемость |

### 🟡 Medium — следом

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **13.3** | F42: Tool-use history — показ вызванного инструмента и результата | 3–4ч | UX для Agent mode |
| **13.4** | F41: Multi-modal prompts (изображение + текст + аудио в одном запросе) | 6–8ч | Объединение Vision + Audio |

### 🟢 Low — по возможности

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **13.5** | `AgentExecutorTest` — mock LLM с tool-calling | 3–4ч | Тестовая дыра |
| **13.6** | `AgentSettingsDialog` — выбор разрешённых tools / директорий | 2–3ч | UX + безопасность |
| **13.7** | `AgentSandbox` — ограничение файловой системы / команд | 3–4ч | Безопасность для Agent mode |
| **13.8** | Хвосты Sprint 12 (если что-то не вошло) | 4–8ч | По ситуации |
| **13.9** | `ToolCallRenderer` — отображение tool call в `chat.js` | 2–3ч | UX для F42 |

---

## 📅 Порядок работы (строгий)

```
13.2 (AgentExecutor) → 13.5 (AgentExecutorTest)
   ↓
13.1 (F43: Agent mode)
   ↓
13.3 (F42: Tool-use history) → 13.9 (ToolCallRenderer)
   ↓
13.4 (F41: Multi-modal prompts)
   ↓
13.6 (AgentSettingsDialog) → 13.7 (AgentSandbox)
   ↓
13.8 (хвосты Sprint 12)
```

**Зависимости:**
- **13.1 (F43)** зависит от **13.2** (AgentExecutor) + **12.1** (Function calling) + **12.2** (MCP).
- **13.3 (F42)** зависит от **13.1** (нужны tool calls в истории).
- **13.4 (F41)** зависит от **12.3** (Vision) и **11.1** (STT).
- **13.6 / 13.7** — независимые, можно параллельно.
- **13.9** — параллельно 13.3.

---

## 📊 Сводка по оценкам

| Фаза | Задачи | Оценка |
|---|---|---|
| 🔴 High — Agent mode + AgentExecutor | 13.1–13.2 | 16–22ч |
| 🟡 Medium — Tool-use history + Multi-modal | 13.3–13.4 | 9–12ч |
| 🟢 Low — Tests + Settings + Sandbox + хвосты | 13.5–13.9 | 14–22ч |
| **Итого** | | **~39–56ч** |

> Если **13.4 + 13.6–13.9** вынести в Sprint 14 (как «Agent+ и polish»), то Sprint 13 сокращается до **~22–32ч** — чистый Agent mode.

---

## 🎯 Рекомендация по разбиению

**Вариант A (Sprint 13 = Agent mode минимальный):**
- 13.1, 13.2, 13.3, 13.5 → **~22–30ч**.
- 13.4, 13.6–13.9 → **Sprint 14** (Agent+ и polish).

**Вариант B (Sprint 13 = Agent mode + Multi-modal + Sandbox, разбить на 13a + 13b):**
- **13a:** 13.1, 13.2, 13.5 → **~19–26ч**.
- **13b:** 13.3, 13.4, 13.6–13.9 → **~20–30ч**.

**Рекомендую вариант A:** сначала минимально рабочий Agent mode (13.1–13.3, 13.5). Потом Multi-modal, Sandbox, Settings — в Sprint 14.

---

## ✅ Definition of Done (для каждой задачи)

1. Issue создан и привязан к milestone `Sprint 13`.
2. Ветка от свежего master (после Sprint 12).
3. Код написан и покрыт тестами (coverage не падает).
4. `mvn clean verify` локально зелёный.
5. PR создан с `Closes #NN`.
6. CI на PR зелёный, Sonar QG Passed.
7. Squash and merge.
8. Ветка удалена, CI на master зелёный.

---

## 🎯 Что важно не забыть

- **Agent mode (13.1)** — потенциально опасная фича (выполнение команд в терминале). Нужен `AgentSandbox` (13.7) с ограничениями: разрешённые команды / директории / таймауты. Без этого — нельзя.
- **AgentExecutor (13.2)** — plan → tool → observe → repeat. Цикл должен иметь **жёсткий лимит итераций** (например, 10), иначе LLM может зациклиться.
- **Tool-use history (13.3)** — показывать свернутым блоком в `chat.js` (какой tool, какие args, какой результат). Хорошо сочетается с Thinking mode (12.6).
- **Multi-modal (13.4)** — `AIChatMessage` потребует поля `images` (base64) и `audio` (файл + транскрипт). `OllamaLlmService` — передавать в `/api/chat` в нужном формате.
- **Sandbox (13.7)** — на уровне ОС: `ProcessBuilder` с ограниченным `PATH`, `HOME`, `timeout`. Не пускать `rm -rf /`, `curl` наружу, и т.п.
- **AgentSettingsDialog (13.6)** — разрешённые tools, директории, команды. Сохранять в SQLite config (Sprint 9).
- **i18n** — если 10.11 (F7) уже сделан, все строки Agent UI идут через `ResourceBundle`.
- **Хвосты Sprint 12 (13.8)** — если 12.9 (Audio+) или 12.12 (VisionRenderer) не вошли, добить здесь.

---

## 📌 Целевые метрики после Sprint 13

| Метрика | После Sprint 12 | После Sprint 13 |
|---|---|---|
| Тестов | ~560 | ~580 |
| Coverage | 86%+ | 86%+ |
| Duplications | 0.0% | 0.0% |
| QG | Passed | Passed |
| Security | A | A |
| LOC | ~6.0k | ~6.4k (+ Agent mode) |
| `ChatView` | ~250 | ~280 (tool-use history) |
| `AppConfig` | ~120 | ~140 (agent settings) |
| **Agent mode** | ❌ | ✅ |
| **Tool-use history** | ❌ | ✅ |
| **Multi-modal** | ❌ | ✅ (если вариант B) |
| **Sandbox** | ❌ | ✅ (если вариант B) |

---

## 📌 Итог

**Sprint 13 — это «Agent mode + Tool-use history + Multi-modal prompts».**  
Если выбрать **вариант A** — это **~22–30ч**, безопасно и предсказуемо.  
Если **вариант B** — это **~39–56ч**, полный Agent + Sandbox + Settings.

Рекомендую **вариант A** + выделить **Sprint 14** под Multi-modal, Sandbox, Settings и long-term (release workflow, TestFX, docs).

**После Sprint 13 закрыто:**
- Sprint 1–5 — базовый чат, LLM, настройки, темы, экспорт, поиск, tech debt.
- Sprint 6–7 — P0-фиксы, рефакторинг God-классов, хрупкие места.
- Sprint 8 — Model Manager + SQLite infrastructure.
- Sprint 9 — persist history + SQLite config + UI past chats.
- Sprint 10 — FTS5, Multi-chat, Dual-LLM, Medium/Low polish.
- Sprint 11 — Audio (STT, TTS, push-to-talk).
- Sprint 12 — Function calling + MCP + Vision + Thinking + JSON mode.
- Sprint 13 — Agent mode + Tool-use history.

**Осталось в Full-сценарии:**
- Sprint 14 — Multi-modal prompts, Agent Sandbox, Agent Settings + long-term (release workflow, TestFX, docs).