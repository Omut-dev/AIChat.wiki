# 🗓 Sprint 7 — План

**Статус:** ⚪ Planned (начинается после закрытия Sprint 6)  
**Baseline (предполагаемый, после Sprint 6):** ~410 тестов · coverage 80%+ · 0 issues · 0 duplications · Sonar QG Passed  
**Длительность:** ~37–55ч  
**Цель:** закрыть оставшиеся P1/P2 из ревью, добить God-классы до ~150 строк, убрать хрупкие места, начать крупные фичи (Model Manager, SQLite).

---

## 🎯 Приоритеты (High → Low)

### 🔴 High — сначала, крупные фичи и структурные вещи

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **7.1** | `ChatView` → MVC: `ChatPresenter` / `ChatViewController` / `ChatToolbarController` / `ChatInputController` / `ChatStatusController` / `ChatThemeController` / `ChatHotkeyController` | 8–12ч | SRP: довести `ChatView` с ~300 до ~150 строк |
| **7.2** | `OllamaHttpClient` — вынести `isAvailable` / `listModels` / `ping` из `OllamaLlmService` | 4–6ч | SRP + ISP: `OllamaLlmService` — только streaming |
| **7.3** | F12/F13 — Model Manager: список моделей, pull / delete / info | 10–14ч | High из Wiki (F12, F13) |
| **7.4** | F20 — SQLite infrastructure + миграции схемы | 4–6ч | High из Wiki: без неё не будет persist |

### 🟡 Medium — рефакторинг и оптимизация

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **7.5** | `AppConfig` → `SettingsResolver` (после 6.5/6.6, добить до ~100 строк) | 3–4ч | SRP: `AppConfig` после Sprint 6 ~150 строк |
| **7.6** | `submitStreamingRequest` → `CompletableFuture` (вместо `FutureTask` + `AtomicReference`) | 2–3ч | P0.1: упростить управление `cancel` |
| **7.7** | `UserConfig` → `PropertiesStore` (generic key-value) + `UserConfig` (typed facade) | 3–4ч | SRP + чистота: отделить persistence от типизации |
| **7.8** | `RequestBuilder` — `RequestHistoryBuilder` → public API + boundary-тесты (max=1, max=2, system-only) | 2–3ч | KISS + тестируемость |
| **7.9** | `UrlParser.host` → `null` (вместо url-fallback) + обновить `ChatView.hostLabel` | 1–2ч | P1.3: контринтуитивно |
| **7.10** | `TranscriptJson.toJson` — явная проверка `lastUserId != null` | 0.5ч | P1.4: неявный контракт |

### 🟢 Low — хрупкие места и мелочи

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **7.11** | `stripMarkdown` через CommonMark AST → plain text (вместо 10 regex) | 4–6ч | P1.6 / KISS |
| **7.12** | `OllamaPing.countOccurrences` → Jackson-парсинг | 1–2ч | P1.7 / KISS |
| **7.13** | `ChatSession.requestRebuild` — убрать `AtomicBoolean` (достаточно `volatile boolean` под `synchronized(this)`) | 0.5ч | P1.8 |
| **7.14** | `AssetLoader` — комментарий про «кэш на процесс» или Caffeine | 1–2ч | P1.5 |
| **7.15** | `ChatJsBridge.deleteMessage` — blank-check на `messageId` | 0.5ч | P2.2 |
| **7.16** | `OllamaLlmService.openTagsConnection` — `Accept: application/json` | 0.5ч | P2.1 |
| **7.17** | `module-info.java` — `jdk.jsobject` deprecation fix (или задокументировать) | 1–2ч | Долгосрочное из Wiki |
| **7.18** | Sonar QG thresholds tuning | 1–2ч | Долгосрочное из Wiki |
| **7.19** | Release workflow на тег `v*` (GitHub Actions) | 3–4ч | Долгосрочное из Wiki |

---

## 📅 Порядок работы (строгий)

```
7.1 (ChatView MVC) → 7.2 (OllamaHttpClient)
   ↓
7.5 (AppConfig → SettingsResolver) → 7.6 (CompletableFuture)
   ↓
7.3 (Model Manager) → 7.4 (SQLite infrastructure)
   ↓
7.7 → 7.8 → 7.9 → 7.10
   ↓
7.11 → 7.12 → 7.13 → 7.14 → 7.15 → 7.16 → 7.17 → 7.18 → 7.19
```

**Зависимости:**
- **7.2** зависит от **7.1** (после MVC — `OllamaHttpClient` проще тестировать).
- **7.4** (SQLite) зависит от **7.3** (Model Manager) — общая инфраструктура.
- **7.5** зависит от **6.5 + 6.6** (`ServersRegistry` + `PromptsRegistry`).
- **7.6** зависит от **6.1 + 6.2** (тест + фикс cancel).
- **7.7** зависит от **7.5** (после `SettingsResolver`).
- **7.11** (stripMarkdown AST) — независимая, Low.

---

## 📊 Сводка по оценкам

| Фаза | Задачи | Оценка |
|---|---|---|
| 🔴 High — God-классы + крупные фичи | 7.1–7.4 | 26–38ч |
| 🟡 Medium — рефакторинг + оптимизация | 7.5–7.10 | 12–17ч |
| 🟢 Low — хрупкие места и мелочи | 7.11–7.19 | 13–22ч |
| **Итого** | | **~51–77ч** |

> Если **7.3 + 7.4 (Model Manager + SQLite)** вынести в **Sprint 8** (как отдельный «фича-спринт»), то Sprint 7 сокращается до **~25–39ч** и становится чистым «refactor + polish» спринтом.

### Рекомендация по разбиению

**Вариант A (Sprint 7 = refactor + polish):**
- 7.1, 7.2, 7.5–7.19 → **~25–39ч**.
- 7.3, 7.4 → **Sprint 8** (features).

**Вариант B (Sprint 7 = refactor + features):**
- 7.1–7.4 + 7.5–7.10 → **~38–55ч**.
- 7.11–7.19 → **Sprint 8**.

**Рекомендую вариант A:** сначала добить God-классы и хрупкие места, потом фичи. Иначе Model Manager + SQLite смешаются с рефакторингом, и PR-ы будут огромными.

---

## ✅ Definition of Done (для каждой задачи)

1. Issue создан и привязан к milestone `Sprint 7`.
2. Ветка от свежего master (после Sprint 6).
3. Код написан и покрыт тестами (coverage не падает).
4. `mvn clean verify` локально зелёный.
5. PR создан с `Closes #NN`.
6. CI на PR зелёный, Sonar QG Passed.
7. Squash and merge.
8. Ветка удалена, CI на master зелёный.

---

## 🎯 Что важно не забыть

- **Не начинать F20 (SQLite) до закрытия 7.1–7.2.** Иначе `ChatView` и `AppConfig` будут мешать.
- **`stripMarkdown` AST (7.11)** — Low; если время поджимает, оставить на Sprint 8.
- **`jdk.jsobject` deprecation (7.17)** — не блокер, но с JDK 24+ это warning. Задокументировать или заменить.
- **Release workflow (7.19)** — не делать до стабилизации `master`. Сначала 7.1–7.10, потом тег.

---

## 📌 Целевые метрики после Sprint 7

| Метрика | После Sprint 6 | После Sprint 7 |
|---|---|---|
| Тестов | ~410 | ~450 |
| Coverage | 80%+ | 82%+ |
| Duplications | 0.0% | 0.0% |
| Open issues (Sonar) | 0 | 0 |
| Quality Gate | Passed | Passed |
| Security rating | A | A |
| Lines of Code | ~3.6k | ~3.4k |
| `ChatView` | ~300 | ~150 |
| `AppConfig` | ~150 | ~100 |
| `OllamaLlmService` | смешивает streaming + HTTP | только streaming |

---

## 📌 Итог

**Sprint 7 — это «добить God-классы + начать крупные фичи».**  
Если выбрать **вариант A** (refactor + polish) — это **~25–39ч**, безопасно и предсказуемо.  
Если **вариант B** (refactor + features) — это **~38–55ч**, но PR-ы будут большие.

Рекомендую **вариант A** + выделить **Sprint 8** под Model Manager + SQLite, чтобы не смешивать рефакторинг и новые фичи.