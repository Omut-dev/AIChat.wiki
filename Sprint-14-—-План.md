# 🗓 Sprint 14 — План

**Статус:** ⚪ Planned (финальный спринт Full-сценария, начинается после закрытия Sprint 13)  
**Baseline (после Sprint 13):** ~580 тестов · coverage 86%+ · 0 issues · 0 duplications · Sonar QG Passed · Agent mode работает  
**Длительность:** ~30–46ч  
**Цель:** добить хвосты Full-сценария — **Multi-modal prompts** (F41), **Agent Sandbox** (13.7), **Agent Settings** (13.6), плюс **long-term задачи** (release workflow, TestFX, docs, deprecation fix). После Sprint 14 — релиз **v1.0**.

---

## 🎯 Приоритеты (High → Low)

### 🔴 High — сначала, критично для релиза

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **14.1** | `AgentSandbox` — ограничение ФС, команд, таймаутов | 3–4ч | Без него Agent mode опасен |
| **14.2** | `AgentSettingsDialog` — выбор разрешённых tools / директорий | 2–3ч | UX + безопасность |
| **14.3** | F41: Multi-modal prompts (изображение + текст + аудио) | 6–8ч | Закрывает Full-сценарий по мультимодальности |
| **14.4** | Release workflow на тег `v*` (GitHub Actions) | 3–4ч | Без него нет релиза v1.0 |

### 🟡 Medium — следом

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **14.5** | `README.md` + `SECURITY.md` — финальная документация | 2–3ч | Для публичного релиза |
| **14.6** | TestFX для UI-тестов (базовый setup + 2–3 теста) | 8–12ч | UI до сих пор 0% покрытия |
| **14.7** | `AgentExecutorTest` — mock LLM с tool-calling | 3–4ч | Тестовая дыра (если не вошло в Sprint 13) |

### 🟢 Low — по возможности

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **14.8** | `jdk.jsobject` deprecation fix (или задокументировать) | 1–2ч | Warning с JDK 24+ |
| **14.9** | Sonar QG thresholds tuning | 1–2ч | Финальная настройка |
| **14.10** | `CHANGELOG.md` — сводка всех спринтов | 1–2ч | Для релиза |
| **14.11** | `LICENSE` — проверить MIT и copyright | 0.5ч | Юридическая чистота |
| **14.12** | Хвосты Sprint 13 (если что-то не вошло) | 4–8ч | По ситуации |

---

## 📅 Порядок работы (строгий)

```
14.1 (AgentSandbox) → 14.2 (AgentSettingsDialog)
   ↓
14.3 (F41: Multi-modal prompts)
   ↓
14.7 (AgentExecutorTest) → 14.6 (TestFX setup)
   ↓
14.4 (Release workflow) → 14.5 (README + SECURITY.md)
   ↓
14.10 (CHANGELOG) → 14.11 (LICENSE)
   ↓
14.8 (jdk.jsobject) → 14.9 (Sonar tuning)
   ↓
14.12 (хвосты Sprint 13)
```

**Зависимости:**
- **14.2** зависит от **14.1** (Sandbox) + **13.6** (если не вошло).
- **14.3** зависит от **12.3** (Vision) + **11.1** (STT).
- **14.4** — независимая, можно параллельно.
- **14.6** зависит от **14.4** (release) — финальный UI-тест перед тегом.
- **14.10** зависит от **14.4** (release workflow).

---

## 📊 Сводка по оценкам

| Фаза | Задачи | Оценка |
|---|---|---|
| 🔴 High — Sandbox + Settings + Multi-modal + Release | 14.1–14.4 | 14–19ч |
| 🟡 Medium — Docs + TestFX + Agent test | 14.5–14.7 | 13–19ч |
| 🟢 Low — Deprecation + tuning + CHANGELOG + LICENSE + хвосты | 14.8–14.12 | 7–14ч |
| **Итого** | | **~34–52ч** |

> Если **14.6 (TestFX)** вынести в отдельный спринт или отложить, то Sprint 14 сокращается до **~26–40ч**.

---

## 🎯 Рекомендация по разбиению

**Вариант A (Sprint 14 = релиз v1.0 без TestFX):**
- 14.1–14.5, 14.7, 14.8–14.12 → **~26–40ч**.
- 14.6 (TestFX) → **Sprint 15 / post-release**.

**Вариант B (Sprint 14 = релиз v1.0 + TestFX, разбить на 14a + 14b):**
- **14a (release):** 14.1–14.5, 14.7, 14.10–14.12 → **~22–34ч**.
- **14b (TestFX):** 14.6 + 14.8 + 14.9 → **~10–16ч**.

**Рекомендую вариант A:** сначала релиз v1.0. TestFX — после, отдельным спринтом, потому что он не блокирует релиз, но может занять 1–2 недели.

---

## ✅ Definition of Done (для каждой задачи)

1. Issue создан и привязан к milestone `Sprint 14`.
2. Ветка от свежего master (после Sprint 13).
3. Код написан и покрыт тестами (coverage не падает).
4. `mvn clean verify` локально зелёный.
5. PR создан с `Closes #NN`.
6. CI на PR зелёный, Sonar QG Passed.
7. Squash and merge.
8. Ветка удалена, CI на master зелёный.

### Дополнительно для 14.4 (Release workflow)

- Тег `v1.0.0` создан.
- GitHub Release создан с артефактами (jar + javadoc + checksums).
- `README.md` обновлён с ссылкой на релиз.
- `CHANGELOG.md` содержит все изменения Sprint 1–14.

---

## 🎯 Что важно не забыть

- **AgentSandbox (14.1)** — критично для безопасности. Ограничения:
  - Whitelist разрешённых команд (или blacklist опасных: `rm -rf`, `curl` наружу, `sudo`).
  - Whitelist разрешённых директорий (не пускать в `~/.ssh`, `/etc`, `/root`).
  - Timeout на каждую команду (например, 30 сек).
  - Захват stderr в tool-result.
- **Multi-modal (14.3)** — `AIChatMessage` уже имеет `images` (Sprint 12) и `audio` (Sprint 11). Объединить в один запрос к Ollama `/api/chat`.
- **Release workflow (14.4)** — `.github/workflows/release.yml` на `push: tags: v*`. Артефакты: `AIChat-1.0.0.jar`, `AIChat-1.0.0-sources.jar`, `checksums.txt`.
- **TestFX (14.6)** — только базовый setup + 2–3 smoke-теста (`ChatViewBuilder` build, `ChatDialogs.editMessage` open/close). Полное UI-покрытие — post-release.
- **`jdk.jsobject` (14.8)** — deprecated с JDK 24. Если не блокер — задокументировать в `SECURITY.md` / `README.md` как known limitation.
- **Sonar QG (14.9)** — финальная настройка thresholds (coverage 86%+, duplications 0%, security A). Не понижать планку.
- **Хвосты Sprint 13 (14.12)** — если что-то из 13.4–13.9 не вошло, добить здесь.
- **LICENSE (14.11)** — MIT License, copyright owner — Alexander Pyankov (или Omut-city, как в GitHub).

---

## 📌 Целевые метрики после Sprint 14 (релиз v1.0)

| Метрика | После Sprint 13 | После Sprint 14 (v1.0) |
|---|---|---|
| Тестов | ~580 | ~600 |
| Coverage | 86%+ | 87%+ (с TestFX) |
| Duplications | 0.0% | 0.0% |
| QG | Passed | Passed |
| Security | A | A |
| LOC | ~6.4k | ~6.6k |
| `ChatView` | ~280 | ~280 (после всех рефакторингов) |
| `AppConfig` | ~140 | ~140 |
| **Agent Sandbox** | ❌ | ✅ |
| **Multi-modal** | ❌ | ✅ |
| **Release v1.0** | ❌ | ✅ |
| **TestFX** | ❌ | ✅ (базовый) |
| **Документация** | Частично | Полная (README + SECURITY + CHANGELOG) |

---

## 📌 Итог

**Sprint 14 — это «финальный релиз v1.0».**  
Если выбрать **вариант A** — это **~26–40ч**, без TestFX (post-release).  
Если **вариант B** — это **~34–52ч**, с TestFX.

Рекомендую **вариант A** + TestFX в отдельный спринт post-release, потому что TestFX не блокирует релиз, но может занять 1–2 недели.

**После Sprint 14 закрыто (Full-сценарий):**
- Sprint 1–5 — базовый чат, LLM, настройки, темы, экспорт, поиск, tech debt.
- Sprint 6–7 — P0-фиксы, рефакторинг God-классов, хрупкие места.
- Sprint 8 — Model Manager + SQLite infrastructure.
- Sprint 9 — persist history + SQLite config + UI past chats.
- Sprint 10 — FTS5, Multi-chat, Dual-LLM, Medium/Low polish.
- Sprint 11 — Audio (STT, TTS, push-to-talk).
- Sprint 12 — Function calling + MCP + Vision + Thinking + JSON mode.
- Sprint 13 — Agent mode + Tool-use history.
- Sprint 14 — Multi-modal + Agent Sandbox + Release v1.0 + Docs.

**Что осталось за пределами Full-сценария (пост-релиз, по желанию):**
- Полное TestFX-покрытие UI.
- `jdk.jsobject` deprecation fix.
- Release workflow для разных платформ (Windows / macOS / Linux installers).
- Telemetry opt-in (не противоречит «offline by default», если по умолчанию off).
- Плагины (внешние расширения).

**Итог:** **Full-сценарий AIChat = 14 спринтов, ~250–320ч, релиз v1.0.** 🎉