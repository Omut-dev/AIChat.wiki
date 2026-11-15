# 🗓 Sprint 11 — План

**Статус:** ⚪ Planned (начинается после закрытия Sprint 10)  
**Baseline (после Sprint 10):** ~500 тестов · coverage 85%+ · 0 issues · 0 duplications · Sonar QG Passed · FTS5 · Multi-chat · Dual-LLM · i18n  
**Длительность:** ~22–32ч  
**Цель:** закрыть **Audio** из Wiki Features (F30–F32) + добить хвосты, если что-то не вошло в Sprint 10.

---

## 🎯 Приоритеты (High → Low)

### 🔴 High — сначала, крупные фичи

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **11.1** | F30: Speech-to-Text через Whisper (локальный) | 8–12ч | Основной audio-сценарий |
| **11.2** | F31: Text-to-Speech (озвучка ответов) | 6–8ч | Дополнительный audio-сценарий |

### 🟡 Medium — если останется время

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **11.3** | F32: Push-to-talk (голосовой ввод) | 4–6ч | UX-улучшение для F30 |
| **11.4** | `WhisperClient` — отдельный HTTP-клиент (по аналогии с `OllamaHttpClient`) | 3–4ч | SRP + тестируемость |
| **11.5** | `WhisperClientTest` — mock HTTP через `StubHttpServer` | 2–3ч | Тестовая дыра |

### 🟢 Low — по возможности

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **11.6** | `TtsClient` — HTTP-клиент для TTS (например, локальный Piper / Coqui) | 3–4ч | SRP + тестируемость |
| **11.7** | `AudioRecorder` — запись с микрофона (Java Sound API) | 4–6ч | Нужен для F30 / F32 |
| **11.8** | `AudioSettingsDialog` — выбор микрофона / устройства вывода | 2–3ч | UX |
| **11.9** | Хвосты Sprint 10 (если что-то не вошло) | 4–8ч | По ситуации |

---

## 📅 Порядок работы (строгий)

```
11.4 (WhisperClient) → 11.5 (WhisperClientTest) → 11.1 (F30: STT)
   ↓
11.7 (AudioRecorder) → 11.3 (F32: Push-to-talk)
   ↓
11.6 (TtsClient) → 11.2 (F31: TTS)
   ↓
11.8 (AudioSettingsDialog) → 11.9 (хвосты Sprint 10)
```

**Зависимости:**
- **11.1 (F30)** зависит от **11.4 + 11.5** (WhisperClient + тесты) и **11.7** (AudioRecorder для записи).
- **11.2 (F31)** зависит от **11.6** (TtsClient).
- **11.3 (F32)** зависит от **11.7** (AudioRecorder) и **11.1** (WhisperClient).
- **11.8** — независимая, можно параллельно.
- **11.9** — только если что-то осталось из Sprint 10.

---

## 📊 Сводка по оценкам

| Фаза | Задачи | Оценка |
|---|---|---|
| 🔴 High — STT + TTS | 11.1–11.2 | 14–20ч |
| 🟡 Medium — Push-to-talk + WhisperClient | 11.3–11.5 | 9–13ч |
| 🟢 Low — TtsClient + AudioRecorder + Settings + хвосты | 11.6–11.9 | 13–21ч |
| **Итого** | | **~36–54ч** |

> Если **11.6–11.8** вынести в Sprint 12 (как «Audio+»), то Sprint 11 сокращается до **~22–32ч** — чистый STT + TTS + push-to-talk.

---

## 🎯 Рекомендация по разбиению

**Вариант A (Sprint 11 = STT + TTS + push-to-talk):**
- 11.1, 11.2, 11.3, 11.4, 11.5 → **~23–33ч**.
- 11.6, 11.7, 11.8, 11.9 → **Sprint 12** (Audio+).

**Вариант B (Sprint 11 = Audio полный, разбить на 11a + 11b):**
- **11a:** 11.1, 11.2, 11.4, 11.5 → **~19–27ч**.
- **11b:** 11.3, 11.6, 11.7, 11.8, 11.9 → **~17–27ч**.

**Рекомендую вариант A:** сначала STT + TTS + push-to-talk. AudioRecorder, TtsClient, AudioSettingsDialog — в Sprint 12, потому что они не блокируют базовый audio-сценарий.

---

## ✅ Definition of Done (для каждой задачи)

1. Issue создан и привязан к milestone `Sprint 11`.
2. Ветка от свежего master (после Sprint 10).
3. Код написан и покрыт тестами (coverage не падает).
4. `mvn clean verify` локально зелёный.
5. PR создан с `Closes #NN`.
6. CI на PR зелёный, Sonar QG Passed.
7. Squash and merge.
8. Ветка удалена, CI на master зелёный.

---

## 🎯 Что важно не забыть

- **Whisper локально** — модель должна быть скачана (например, `whisper.cpp` или `faster-whisper`). Это не часть AIChat, но нужна для тестов.
- **STT streaming** — Whisper обычно не streaming. Либо записываем файл → отправляем → ждём. Либо `whisper.cpp` с `--stream`. Решить до 11.1.
- **TTS локально** — Piper / Coqui. Нужна модель. Если нет — F31 в бэклог.
- **AudioRecorder** — Java Sound API (`javax.sound.sampled`). Нужно `requires java.desktop` (уже есть в `module-info.java`).
- **AudioSettingsDialog** — выбор устройства ввода. Java Sound API даёт `Mixer.Info[]`, оттуда выбираем.
- **i18n** — если 10.11 (F7) уже сделан, все строки AudioSettingsDialog должны идти через ResourceBundle.
- **Хвосты Sprint 10** — если 10.13 (Branching) или 10.14 (Hotkeys) не вошли, добить здесь.

---

## 📌 Целевые метрики после Sprint 11

| Метрика | После Sprint 10 | После Sprint 11 |
|---|---|---|
| Тестов | ~500 | ~520 |
| Coverage | 85%+ | 85%+ |
| Duplications | 0.0% | 0.0% |
| QG | Passed | Passed |
| Security | A | A |
| LOC | ~4.8k | ~5.2k (+ Audio) |
| `ChatView` | ~200 | ~200 (AudioSettingsDialog — отдельный) |
| `AppConfig` | ~100 | ~100 |
| **STT** | ❌ | ✅ Whisper |
| **TTS** | ❌ | ✅ (Piper / Coqui) |
| **Push-to-talk** | ❌ | ✅ |

---

## 📌 Итог

**Sprint 11 — это «Audio: Whisper STT + TTS + push-to-talk».**  
Если выбрать **вариант A** — это **~23–33ч**, безопасно и предсказуемо.  
Если **вариант B** — это **~36–54ч**, полный audio.

Рекомендую **вариант A** + выделить **Sprint 12** под Audio+ (AudioRecorder, TtsClient, AudioSettingsDialog) вместе с MCP / Tools / Vision / Thinking.

**После Sprint 11 закрыто:**
- Sprint 1–5 — базовый чат, LLM, настройки, темы, экспорт, поиск, tech debt.
- Sprint 6–7 — P0-фиксы, рефакторинг, хрупкие места.
- Sprint 8 — Model Manager + SQLite infrastructure.
- Sprint 9 — persist history + SQLite config + UI past chats.
- Sprint 10 — FTS5, Multi-chat, Dual-LLM, Medium/Low polish.
- Sprint 11 — Audio (STT, TTS, push-to-talk).

**Осталось в Full-сценарии:**
- Sprint 12 — MCP + Tools + Vision + Thinking (+ Audio+, если вариант A).
- Sprint 13 — Agent mode + Function calling.
- Sprint 14 — Long-term (release workflow, TestFX, docs).